# Measuring client-observable consistency of ceph-fuse

> **Main project repository:** https://github.com/GuTaoZi/cephfuse-consistency. The checker, the testbed, the other patches, the recorded data and the report (`CS7610_Final_Report.pdf`) are there.
> 

This repository is part of the CS7610 (Foundations of Distributed Systems) final project
*Measuring Client-Observable Consistency of Distributed Userspace File Systems*. It contains the Ceph v19.2.7 source tree with the consistency-monitor patch applied: a log-only monitor for the ceph-fuse client that checks I0, I1, I1-async and I2. The guide below explains how to build `ceph-fuse` and `libceph-common` from this tree.

## Ceph v19.2.7 + consistency-monitor Build Guide

This directory (`ceph-19.2.7/`) already has `consistency-monitor.diff` applied.
This document describes what was applied, how it was verified, and how to build `ceph-fuse` and `libceph-common` from this tree.

- Patch sources: `./consistency-monitor/consistency-monitor.diff`, `./consistency-monitor/consistency-monitor-i0-delta.diff`
- Patch description: `./consistency-monitor.md`
- Reference trees for comparison: `./patched/monitor-only/`, `./patched/fc-revoke+monitor/`

---

### 1. What this tree contains

`consistency-monitor.diff` (all of I0, I1, I1-async, and I2) was applied to the pristine v19.2.7 source with `patch -p1` (no offset, no fuzz).
`consistency-monitor-i0-delta.diff` (I0 only) is **already included** in this full patch. Do not apply it separately; its hunks will conflict.
The delta patch is only used to update a tree that contains the first version (I1/I1-async/I2 only).

| File | Change |
| --- | --- |
| `src/client/Client.cc` | +141 / −2 |
| `src/client/Client.h` | +12 |
| `src/client/Inode.h` | +13 |
| `src/common/options/mds-client.yaml.in` | +13 (new option `client_debug_consistency_monitor`) |

#### Verification results

| Check | Result |
| --- | --- |
| Pristine v19.2.7 + `consistency-monitor.diff` ↔ `code/patched/monitor-only` | All 4 files byte-for-byte identical |
| First version (full patch with the delta reverse-applied) + `consistency-monitor-i0-delta.diff` (fuzz 0) ↔ `code/patched/monitor-only` | All 4 files identical. The body of the regenerated delta diff is also identical to the provided file |
| Pristine + `client-fc-revoke.diff` + `consistency-monitor.diff` ↔ `code/patched/fc-revoke+monitor` | All 4 files identical |
| The 4 files in **this tree** ↔ `code/patched/monitor-only` | Identical |

> The hunk boundaries of the regenerated full diff differ slightly from the provided file. This is because macOS `diff` and GNU `diff` align the same change differently; the resulting patched files are identical.
> 

This tree is the **monitor-only** configuration. It does not include the fc-revoke patch (see Section 8).

SHA-256 checksums (use these to confirm the files are the same inside the build container):

```
29a6441d54cf09ec66b2edbd0afe5fa2328ef675378b3e4f2d31bf67e4f2ed83  src/client/Client.cc
69b47b17b7fb7b5a2cafbcc0937a9310ffef7297c1f73072253ade0e58f34659  src/client/Client.h
cb5fe160e4e93cb64a310324abda9646ae3eb5dcdac1879e3775347880e9104c  src/client/Inode.h
a9971abf59b7015a1e62dc14b9f8ae76566190c2e1178b5725292653052c04d0  src/common/options/mds-client.yaml.in
```

> According to the patch notes (`./consistency-monitor.md`), **the version that includes I0 has never been compiled.** Be sure to go through the checks in Section 6.
> 

#### Checking whether the patch is applied / reverting it (from this directory)

```bash
grep -c "consistency-monitor" src/client/Client.cc
```

```bash
patch -p1 -R --dry-run < ./consistency-monitor/consistency-monitor.diff
```

If the second command finishes without errors, the patch is applied exactly as provided. To actually revert it, run the command without `--dry-run`.

---

### 2. Important: this directory does not build as-is

This tree was downloaded as a GitHub "Source code" archive, so the following are missing:

- **All 24 submodules are empty directories**: `src/rocksdb`, `src/seastar`, `src/fmt`, `src/googletest`, `src/spdk`, `src/jaegertracing/opentelemetry-cpp`, `src/erasure-code/jerasure/*`, `src/isa-l`, `src/zstd`, etc.
- There is neither a `.git` directory nor `src/.git_version`. `src/CMakeLists.txt` reads the version string from one of these, so running cmake as-is fails at the configure stage.

In addition, `ceph-fuse` is Linux-only and cannot be built directly on macOS.

For these reasons, the procedure below runs inside a **Linux build container** (`quay.io/ceph/ceph:v19.2.7`, CentOS Stream 9).
After copying this tree into the container, we **convert it into a v19.2.7 git checkout and populate the submodules.**
A (mixed) `git reset` only moves the index to the v19.2.7 tag and does not touch the working-tree files, so the 4 patched files are preserved.

---

### 3. Prerequisites

- **Docker.**
- **Architecture.** The build output matches the container's architecture. On an Apple Silicon Mac you will get arm64 (aarch64) binaries.
If the testbed runs on an x86_64 Linux server, build on that server (or another x86_64 Linux host). Emulation with `--platform linux/amd64` also works but is very slow.
- **Disk.** At least 20 GB of free space is recommended (source, submodules, Boost, and the build directory).
- **Memory.** A single C++ compile job can use several GB. If you use Docker Desktop, increase its memory allocation; if memory is still insufficient, lower the `-j` value.
- **Network.** You need access to GitHub (submodules) and to the Boost source download (fetched by cmake during the build).

---

### 4. Preparing the build container

#### 4.1 Start the container (host)

```bash
docker volume create cephmon-build
```

```bash
docker run -d --name cephmon-builder --entrypoint sleep -v cephmon-build:/build quay.io/ceph/ceph:v19.2.7 infinity
```

#### 4.2 Copy this tree into the container volume (host)

Run these commands from the `PR5` directory. The local `.git` directory, IDE files (`.idea`, `cmake-build-debug`), `src.zip`, and macOS metadata are excluded. Excluding `.git` matters: step 4.3 creates a fresh git repository that points to the upstream Ceph remote.

```bash
cd ~/Desktop/_Northeastern_/Courseworks/CS7610/PR5
```

```bash
docker exec cephmon-builder mkdir -p /build/ceph
```

```bash
COPYFILE_DISABLE=1 tar -C ceph-19.2.7 --no-mac-metadata --no-xattrs \
  --exclude ./.git --exclude ./.idea --exclude ./cmake-build-debug --exclude ./src.zip --exclude ./build --exclude .DS_Store \
  -cf - . | docker exec -i cephmon-builder tar -C /build/ceph --no-same-owner -xf -
```

Extracting with `--no-same-owner` makes the container's root user the owner of the files, which prevents git's "dubious ownership" error in the next step.

#### 4.3 Convert to a git checkout and populate the submodules (inside the container)

```bash
docker exec -it cephmon-builder bash
```

All subsequent commands are run inside the container.

```bash
command -v git || dnf install -y git
cd /build/ceph
git init -q
git remote add origin <https://github.com/ceph/ceph.git>
git fetch --depth 1 origin tag v19.2.7
git reset -q v19.2.7
git status --short --untracked-files=no
```

The output of the final `git status` must be exactly the following four lines:

```
 M src/client/Client.cc
 M src/client/Client.h
 M src/client/Inode.h
 M src/common/options/mds-client.yaml.in
```

If any other file shows up as  `M` or  `D`, see Section 9. Next, fetch the submodules and verify the patched files.

```bash
git submodule update --init --recursive --depth 1 --jobs 8
git describe --always
sha256sum src/client/Client.cc src/client/Client.h src/client/Inode.h src/common/options/mds-client.yaml.in
```

`git describe` should print `v19.2.7`, and `sha256sum` should print the values listed in Section 1.

---

### 5. Installing dependencies and building (inside the container)

#### 5.1 Dependencies

```bash
dnf install -y dnf-plugins-core epel-release
dnf config-manager --set-enabled crb
./install-deps.sh
```

**You must use libfuse 2.** The release v19.2.7 `ceph-fuse` is linked against libfuse 2, but `cmake/modules/FindFUSE.cmake` picks `fuse3` first if it is installed.

```bash
dnf install -y fuse-devel patchelf
rpm -q fuse3-devel && dnf remove -y fuse3-devel
```

#### 5.2 Configure

The options are the same as in `repos/CS7610_Project_Proposal/testbed/patches/fc-revoke/build.sh`.
`do_cmake.sh` refuses to run if `build/` already exists, so delete it first.

```bash
cd /build/ceph
rm -rf build
./do_cmake.sh -DWITH_TESTS=OFF -DWITH_MANPAGE=OFF -DWITH_RADOSGW=OFF -DWITH_RBD=OFF -DWITH_KRBD=OFF \
  -DWITH_SPDK=OFF -DWITH_SEASTAR=OFF -DWITH_MGR_DASHBOARD_FRONTEND=OFF -DWITH_FMT_HEADER_ONLY=ON \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo -DBOOST_J=$(nproc) \
  -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=lib64
```

Jaeger, LTTng, and RDMA are left at their defaults (ON), as in the release build.
After configure finishes, check that FUSE 2 was detected:

```bash
grep -E '^(WITH_FUSE|FUSE_LIBRARIES|FUSE_INCLUDE_DIR)' build/CMakeCache.txt
```

`WITH_FUSE:BOOL=ON` must be set, and `FUSE_LIBRARIES` must point to `.../libfuse.so`, not `libfuse3.so`.

#### 5.3 Build

The new option modifies the option table in `libceph-common`, so build both targets.

```bash
cmake --build build --target ceph-fuse ceph-common -j$(nproc)
```

If the compiler is killed because it ran out of memory (`c++: fatal error: Killed signal terminated program cc1plus`), lower the `-j` value and rerun. Parts that have already been built will not be recompiled.

---

### 6. Verifying the build output (inside the container)

```bash
ldd build/bin/ceph-fuse | grep -i fuse
strings build/bin/ceph-fuse | grep -c consistency-monitor
strings build/lib/libceph-common.so.2 | grep -c client_debug_consistency_monitor
```

Expected results:

- The first command should show `libfuse.so.2` (if it shows `libfuse3.so.3`, see Section 9).
- The second and third commands should each print a number greater than 0.

---

### 7. Packaging as a testbed image (optional)

This follows the same approach as the fc-revoke image.
Running the patched `ceph-fuse` against the release `/usr/lib64/ceph/libceph-common.so.2` causes a segfault at startup due to an ABI mismatch (`Objecter::OSDSession()`).
Therefore, the `libceph-common.so.2` built from the same tree is installed separately in `/usr/lib64/ceph-patched/`, and the RPATH of `ceph-fuse` is changed to point to that directory.

Inside the container:

```bash
mkdir -p /build/out/lib
cp build/bin/ceph-fuse /build/out/ceph-fuse
cp -L build/lib/libceph-common.so.2 /build/out/lib/libceph-common.so.2
patchelf --force-rpath --set-rpath /usr/lib64/ceph-patched /build/out/ceph-fuse
strip --strip-debug /build/out/lib/libceph-common.so.2
```

On the host (in the `PR5` directory, on the machine that has the base image `cephfuse-testbed/ceph:v19.2.7`):

```bash
docker cp cephmon-builder:/build/out ./monitor-image
```

```bash
cp code/consistency-monitor/consistency-monitor.diff monitor-image/
```

```bash
cat > monitor-image/Dockerfile <<'EOF'
FROM cephfuse-testbed/ceph:v19.2.7
LABEL org.cs7610.patch="consistency-monitor: I0, I1, I1-async, I2 (log only)"
RUN mv /usr/bin/ceph-fuse /usr/bin/ceph-fuse.orig
COPY lib/libceph-common.so.2 /usr/lib64/ceph-patched/libceph-common.so.2
COPY ceph-fuse /usr/bin/ceph-fuse
COPY consistency-monitor.diff /usr/share/doc/consistency-monitor.diff
EOF
```

```bash
docker build -t cephfuse-testbed/ceph:v19.2.7-monitor-i0 monitor-image
```

```bash
docker run --rm --entrypoint bash cephfuse-testbed/ceph:v19.2.7-monitor-i0 -c 'ldd /usr/bin/ceph-fuse | grep -E "fuse|ceph-common"'
```

The output should show `libceph-common.so.2 => /usr/lib64/ceph-patched/libceph-common.so.2` and `libfuse.so.2`.

> Why the tag is `v19.2.7-monitor-i0`: the existing `v19.2.7-monitor` image is the first version without I0, and all results so far were produced with that image. If it is acceptable to overwrite it, you may use `v19.2.7-monitor` instead.
Do not run `tb build` with this tag.
> 

#### Running

Bring up the testbed as a separate cluster:

```bash
TB_PROJECT=cephfuse-mon-$USER TB_NET=172.30.9 CEPH_TAG=v19.2.7-monitor-i0 bash tb up
```

Pass the consistency-monitor option on the **ceph-fuse command line**, not with `ceph config set`. The Ceph monitor (MON) daemons run release builds and do not recognize the new option.

```bash
run_trial.py ... --extra-fuse-args=--client_debug_consistency_monitor=true
```

```bash
run_trial.py ... --extra-fuse-args="--client_debug_consistency_monitor=true --debug_client=5"
```

With the default `--debug-client 1`, I0, I1, I1-async, and I2 are logged. The `fill without Fc` lines require `--debug-client 5`, which makes the logs larger.
For the monitor to work, `fuse_use_invalidate_cb=true` and `fuse_disable_pagecache=false` must be set (both are the defaults).

---

### 8. Building the fc-revoke + monitor configuration

After step 4.3, apply the fc-revoke patch on top. The result is identical to `code/patched/fc-revoke+monitor` (verified). On the host:

```bash
docker cp repos/CS7610_Project_Proposal/testbed/patches/fc-revoke/client-fc-revoke.diff cephmon-builder:/build/
```

Inside the container:

```bash
cd /build/ceph && patch -p1 < /build/client-fc-revoke.diff
```

This directory (`ceph-19.2.7/`) itself remains the monitor-only configuration.

---

### 9. Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| An error about `.git_version` during configure, or an error saying `src/rocksdb` etc. has no `CMakeLists.txt` | Step 4.3 was skipped: there is no `.git` and the submodules are empty. |
| `fatal: detected dubious ownership in repository` | The archive was extracted without `--no-same-owner`. Run `git config --global --add safe.directory /build/ceph`. |
| Files other than the 4 patched files appear in the `git status` output in step 4.3 | These files were altered during the copy (permissions, macOS case-insensitive filenames, etc.). Restore them with `git checkout -- <path>`, **excluding the 4 patched files**. After restoring, recheck the SHA-256 values from Section 1. |
| `git submodule update ... --depth 1` fails | Some servers reject shallow fetches of specific commits. Rerun without `--depth 1`. |
| `do_cmake.sh`: `'build' dir already exists` | Run `rm -rf build` and try again. |
| `ninja: error: unknown target 'ceph-fuse'` | `WITH_FUSE` is OFF or FUSE was not found. Install `fuse-devel`, run `rm -rf build`, and configure again. |
| `ldd` shows `libfuse3.so.3` | `fuse3-devel` is installed. Remove it, run `rm -rf build`, and configure again. |
| `cc1plus` Killed | Out of memory. Lower `-j` or increase Docker's memory allocation. |
| `fuse: unknown option '--client_debug_consistency_monitor=true'` when mounting | The unpatched release `ceph-fuse` was executed. Check that `TB_PROJECT`, `TB_NET`, and `CEPH_TAG` are exported in the current shell, and that `bash tb status` lists this cluster's containers. |
| The patched `ceph-fuse` segfaults immediately on startup | It was mixed with the release `libceph-common.so.2` (ABI mismatch). Use the library built from the same tree together with the RPATH change, as described in Section 7. |

---

### 10. Rebuilding after modifying the source

If you edit files in this directory on the host, copy only the changed files into the container and rebuild. For example:

```bash
docker cp ceph-19.2.7/src/client/Client.cc cephmon-builder:/build/ceph/src/client/Client.cc
```

```bash
docker exec cephmon-builder bash -c "cd /build/ceph && cmake --build build --target ceph-fuse ceph-common -j\$(nproc)"
```

Only the changed files and the files that depend on them are recompiled.
