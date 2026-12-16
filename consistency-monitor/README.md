# consistency-monitor: in-client invariant checks for ceph-fuse (v19.2.7)

`consistency-monitor.diff` applies to Ceph tag v19.2.7 (`patch -p1` from the source root). It also applies on top of `fc-revoke/client-fc-revoke.diff`. 

**Status.** The first version (I1, I1-async, I2) has been compiled and run as the image `cephfuse-testbed/ceph:v19.2.7-monitor` (v19.2.7 without fc-revoke). The results are below. The current diff adds check I0, motivated by those results; I0 has **not been compiled yet**. A tree that already has the first version needs only `consistency-monitor-i0-delta.diff`.

## Files

| File | Purpose |
| --- | --- |
| `consistency-monitor.diff` | full patch against v19.2.7 (I0, I1, I1-async, I2) |
| `consistency-monitor-i0-delta.diff` | I0 only, for a tree that already has the first version |
| `align_monitor.py` | aligns monitor lines with props.py stale windows |

## What it checks

ceph-fuse cannot see reads that the kernel answers from its page cache, so it cannot observe a stale read itself. Instead it checks the invariant whose violation makes a stale read possible:

> File data that the kernel may serve from its page cache must stay covered by a valid Fc.
> 

The monitor checks the two moments at which that coverage ends.

| Check | Logged when | Related result |
| --- | --- | --- |
| l0 | the client hands file data to the kernel while it holds no Fc; 
logged once per inode until the next full invalidation is scheduled | stale reads that start before any I1 |
| **I1** | the client tells the MDS it no longer holds Fc on an inode whose data it handed to the kernel since the last full invalidation it scheduled | Result 1 (stale read with no fault) |
| **I1-async** | as I1, but the invalidation was scheduled and had not yet run | tracker #69761 window |
| **I2** | a session lease lapses while such an inode is still uncovered | stale reads during a partition |

A violation means coverage was lost, so a stale read became *possible*. It does not mean a stale read occurred:

`props.py` reports what readers saw, and the monitor reports when and how coverage was lost. In a single-writer workload, for example, the writer's own pages trigger I1 but cannot be stale (see Results).

The monitor only writes log lines. It does not change what the client does.

## How it works

Each `Inode` gets five fields (`Inode.h`):

- `kc_fill_gen` is incremented whenever file data goes into the kernel page cache: a FUSE read reply (`Client::ll_read`) or a write-through write (`Client::ll_write`). Files opened with `O_DIRECT` are skipped.
- `kc_inval_gen` is set to `kc_fill_gen` when a full-file invalidation is scheduled
(`Client::_schedule_invalidate_callback` with `off == 0 && len == 0`).
- `kc_inval_done_gen` is set when that invalidation has run (`C_Client_CacheInvalidate::finish`, after the kernel callback returns; 
it takes `client_lock` there, as the existing comment allows).
- `kc_fills_without_fc` counts fills made while the client held neither Fc nor LazyIO. Each one is logged at `debug_client=5` as `fill without Fc`.
- `kc_nofc_since_inval` is set by the first such fill and cleared when a full invalidation is scheduled. It limits I0 to one line per inode per period without coverage.

The kernel may hold uncovered data while `kc_fill_gen > kc_inval_gen`.

- **I0** is checked in `Client::_chk_note_fill`, called from `ll_read` and `ll_write`.
- **I1** is checked in `Client::send_cap`, where `cap->implemented` loses Fc. That message is how the MDS learns that the client gave up Fc. The check is skipped while another MDS's cap still implements Fc, and when LazyIO is held, because LazyIO relaxes coherence on purpose.
- **I2** is checked at the end of `Client::tick()`, once per lapse of each session's `cap_ttl`. It runs last so that anything earlier in the tick that drops caches for a lapsed lease (such as the
stale-lease patch) counts as covering.

## Enabling it

The monitor runs only when all of these hold:

- `client_debug_consistency_monitor=true` (new option, default false);
- `fuse_use_invalidate_cb=true` (the default), so ceph-fuse opens files with `keep_cache`;
- `fuse_disable_pagecache=false` (the default).

Pass the option on the ceph-fuse command line, not with `ceph config set`: the monitors run the release build and do not know the new option. With `run_trial.py`, attach the value with `=`; argparse rejects a separate value that starts with `--`:

```
run_trial.py ... --extra-fuse-args=--client_debug_consistency_monitor=true
run_trial.py ... --extra-fuse-args="--client_debug_consistency_monitor=true --debug_client=5"
```

The harness default `--debug-client 1` logs I0, I1, I1-async and I2. Per-fill lines need `--debug-client 5` and make the logs large.

If the mount fails with `fuse: unknown option '--client_debug_consistency_monitor=true'`, the release ceph-fuse ran, not the patched one: it does not know the option and passes it to FUSE. Check that `TB_PROJECT`, `TB_NET` and `CEPH_TAG` are exported in the current shell and that `bash tb status` lists this cluster's containers.

## Building and running

1. **Builder.** A container from `quay.io/ceph/ceph:v19.2.7` with the source in a volume at `/build/ceph`. If `install-deps.sh` reports missing packages, enable EPEL and CRB first
(`dnf install -y dnf-plugins-core epel-release && dnf config-manager --set-enabled crb`).
2. **libfuse 2.** The release v19.2.7 ceph-fuse links libfuse 2, and CMake uses libfuse 3 whenever it is installed.
Install `fuse-devel`, not `fuse3-devel`. If `WITH_FUSE` is OFF in `build/CMakeCache.txt`, there is no `ceph-fuse` target.
3. **Configure** with the options in `fc-revoke/build.sh`. `do_cmake.sh` refuses to run if `build/` exists.
4. **Build both targets.** The new option changes the generated option table, which lives in `libceph-common`:

```
cmake --build build --target ceph-fuse ceph-common -j24
```

1. **Check the binary** before packaging. Expect `libfuse.so.2` and a non-zero count:

```
ldd build/bin/ceph-fuse | grep -i fuse
strings build/bin/ceph-fuse | grep -c consistency-monitor
```

1. **Package** as the fc-revoke image does: `patchelf --force-rpath --set-rpath /usr/lib64/ceph-patched` on `ceph-fuse`, `strip --strip-debug` on `libceph-common.so.2` (copied with `cp -L`), and a Dockerfile `FROM cephfuse-testbed/ceph:v19.2.7` that installs both. The image's entrypoint needs `ROLE`, so inspect it with
`docker run --rm --entrypoint bash <image> -c 'ldd /usr/bin/ceph-fuse'`.
2. **Run** on a separate cluster, e.g. `TB_PROJECT=cephfuse-mon-$USER TB_NET=172.30.9 CEPH_TAG=v19.2.7-monitor bash tb up`. Do not run `tb build` with that tag.

`align_monitor.py runs/<trial>/` prints, per client, the count and first and last time of each check next to the stale windows from props.py, all in seconds since `workload_start`. Run props.py on the trial first.

## Results so far (v19.2.7, monitor only, no fault)

All runs used `--fault none --paths fd,reopen,mmap,stat --session-timeout 30`. Writer client1, readers client2 and client3. Each configuration was run once; the timings below need repetition before they support a general claim.

**60 s run (`v19-f2-20261130-021839`).** props.py: 7,117 of 7,395 content reads stale (96%); fd 2,388, reopen 2,340 (P2), mmap 2,389 (documented E3); every reader window lasted to the end (censored, 59.7-60.1 s). This matches the release v19.2.7 control (96.6%, 60.1 s+), so the build behaves as the release build and the monitor does not change behaviour.

| Client | I1 | First I1 | First stale read | I1-async |
| --- | --- | --- | --- | --- |
| client1 (writer) | 565 | 0.095 s | none | 225, until 60.0 s |
| client2 | 568 | 0.509 s | 0.537 s (fd, mmap) | 82, last at 13.0 s |
| client3 | 568 | 0.297 s | 0.098 s (reopen) | 78, last at 13.0 s |

No I2 (no lease lapsed).

- On client2, I1 preceded the stale window by 28 ms.
- On client3, the stale window started about 200 ms **before** the first I1. A reader that holds Fc cannot read
stale data before it releases Fc, so this points to data handed to the kernel without Fc (MIX), which produces no
I1. I0 was added to timestamp exactly this case at the default log level.
- I1 recurs about 9.5 times per second on every client: each lock transition releases Fc without invalidation.
After 13 s the readers never take the invalidation path again (no more I1-async).
- The writer logs as many I1 as the readers but has no stale reads: its pages hold its own latest writes, and no
other client writes. I1 marks exposure, not an observed stale read.

**20 s run at `--debug-client 5` (`v19-f2-dbg5-20261130-185119`).** Writer: 96 of 96 writes acknowledged; final state v96, no acknowledged write lost. Readers: 89-90% of fd, reopen and mmap reads stale, and 94 of the 96 versions never seen; `stat` never stale. Size and mtime are fresh while the content is stale, so an application that checks mtime before re-reading still gets old data. The `fill without Fc` lines of this run have not been analysed yet.

**Excluded.** The first 60 s run (`v19-f2-20261130-021724`) ran far longer than 60 s (20,014 reads, a 166.5 s window) and has 2,518 P1 violations; it is left out until that is explained.

## Expected results (hypotheses still to test)

| Setup | props.py | Monitor, expected |
| --- | --- | --- |
| v19.2.7, no fault, `--debug-client 5` (done, not analysed) | readers stuck | client3: I0 or `fill without Fc` before its first stale read |
| + fc-revoke | stale reads ~3.4%, at most ~0.4 s | no I1; I1-async; I0 in MIX periods |
| + fc-revoke, `--writer-hold-open` | not measured | no lock transitions, so no Fc release: I0 but no I1. If stale reads remain, fc-revoke does not cover data filled in MIX |
| + fc-revoke, partition longer than `session_timeout` | stale run 20-24 s | I2 on the cut-off reader |
| + fc-revoke + stale-lease, same partition | stale run at most 0.4 s | no I2 |
| v20.2.5 (libfuse 3), no fault | no stale `read()` | I1 still expected: the Client condition is unchanged, and the kernel's mtime check hides it for `read()` but not for mmap |

## Limitations

- The checks report lost coverage, not stale reads. Whether exposure becomes a stale read depends on whether another client writes; props.py decides that.
- A read that passes the cap check just before an invalidation runs can put pages back after it. FUSE offers no way to order the two, so the monitor counts that data as covered.
- Partial invalidations (truncate ranges) are not counted as covering.
- `_chk_on_inval_done` looks the inode up by vino. If an inode is freed and a new one gets the same vino before the callback finishes, the new inode may be marked as invalidated.
- Monitor and props.py times are aligned through the shared host clock; log timestamps have millisecond resolution.