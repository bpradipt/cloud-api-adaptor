# Embedded Container Image in CAA PodVM

Builds a podvm qcow2 that carries a pre-cached OCI container image inside its
squashfs rootfs.  At boot, `kata-image-cache.service` bind-mounts each cached
layer directory from the squashfs rootfs into the CDH layer store and then
installs the embedded `meta_store.json` into the CDH work directory, so CDH can
serve the image via its `reference_db` without any registry access.

The cache is served only when the pod enables it in the CDH configuration
(`enable_embedded_image_cache = true`, see [Enabling the cache](#enabling-the-cache)).

---

## Architecture

```
Build time (Docker multi-stage → qcow2)
────────────────────────────────────────────────────────────────────────────
Stage 1  cdh-builder     Fetch guest-components at commit GC_REF
                         Build CDH daemon  (LIBC=gnu)                → /cdh-daemon
                         Build cdh-oneshot (LIBC=gnu, ONE_SHOT=true) → /cdh-oneshot
                         NOTE: ONE_SHOT=true renames cdh-oneshot → confidential-data-hub
                         in target/; save daemon BEFORE running ONE_SHOT.

Stage 2  image-puller    mount tmpfs at /run/kata-containers  (avoids overlay-on-
                         overlay EINVAL inside BuildKit's overlay2 storage)
                         cdh-oneshot --config /etc/cdh-build.toml pull-image \
                           --image-url <IMAGE> --bundle-path /tmp/bundle
                           (config: work_dir = /run/kata-containers/image,
                            enable_embedded_image_cache = true)
                           → layers land in /run/kata-containers/image/layers/ as
                             extracted directories (0/, 1/, …)
                           → /run/kata-containers/image/meta_store.json written
                         fail the build if reference_db is empty
                         cp -a layers → /kata-layers (plain directories)

Stage 3  mkosi-builder   Standard mkosi build
                         COPY /cdh-daemon → resources/binaries-tree/.../confidential-data-hub
                         COPY /kata-layers/ → mkosi.skeleton/usr/lib/kata-cache/layers/
                         COPY /meta_store.json → mkosi.skeleton/usr/lib/kata-cache/meta_store.json
                         raise the root-verity hash partition to 256 M
                         mkosi --profile=embedded --profile=<EMBEDDED_PROFILE>
                           Finalise: systemctl enable kata-image-cache.service
                           repart:   squashfs rootfs (1.5 G) + dm-verity (256 M)

Output: system.raw → qemu-img convert → podvm-ubuntu-amd64-embedded.qcow2

Boot time (in VM)
────────────────────────────────────────────────────────────────────────────
kata-image-cache.service   (Before= CDH + kata-agent, instantaneous)
  Step 1: mkdir -p /run/kata-containers/image/layers      ← writable tmpfs
  Step 2: for each layer N in /usr/lib/kata-cache/layers/:
            mount --bind (ro) /usr/lib/kata-cache/layers/N
                              /run/kata-containers/image/layers/N
  Step 3: cp /usr/lib/kata-cache/meta_store.json
             /run/kata-containers/image/meta_store.json
          mount --bind meta_store.json onto itself
             ← last, so CDH only sees the cache once all layers are in place

CDH daemon   reads meta_store.json → reference_db hit for embedded image
             create_bundle: snapshot.mount(bind-mounted layer dirs as lower-dir)
             → overlay mount succeeds, container bundle ready
kata-agent   requests image → CDH resolves from local cache (no network pull)
```

### Why bind-mounts (not a direct squashfs/erofs mount)

Three designs were tried before settling on the current bind-mount approach:

**Design 1: `cp -a` to tmpfs** — copying hundreds of MB of layers before
kata-agent could start delayed startup by several minutes.

**Design 2: direct read-only mount at the CDH layer store path**
(`mount -t squashfs /usr/lib/kata-cache/layers.erofs /run/kata-containers/image/layers`)
This hit two problems:
- Overlay-on-overlay restriction — image-rs creates container snapshots by
  mounting an overlay with the layer store paths as lower-dirs; an overlayfs
  path cannot itself be an overlayfs lower-dir.
- **More critically**: because the layer store path was read-only, any CDH
  code path that attempted to create a new layer directory (e.g., a cache miss
  for a different image, or a failed reference_db lookup) would hit EROFS,
  causing `create_dir_all` to fail and the rollback (`remove_dir_all`) to fail
  with ENOENT because the directory was never created — producing the opaque
  "Failed to decode layer data stream: Failed to roll back when unpacking" error.

**Design 3 (current): bind-mount individual layers onto a writable tmpfs**

```
squashfs rootfs  → /usr/lib/kata-cache/layers/          (read-only)
CDH layer store  → /run/kata-containers/image/layers/    (tmpfs, writable)
   layers/0      → bind-mount from /usr/lib/kata-cache/layers/0 (read-only)
   layers/1      → bind-mount from /usr/lib/kata-cache/layers/1 (read-only)
   ...
   layers/<n>    → plain tmpfs dir for new network-pulled layers
```

`meta_store.json` is installed **after** the bind-mounts.  If any bind-mount
fails, no meta store is installed and CDH falls back to a registry pull instead
of building a container from empty layer directories.

The kata-agent removes `/run/kata-containers` on `CreateSandbox`, before CDH
loads the meta store on its first pull.  Bind-mounting `meta_store.json` onto
itself makes it a mount point, which survives that removal.

### Key paths in the finished VM

| Path | Content |
|---|---|
| `/usr/lib/kata-cache/layers/` | read-only layer directories (in squashfs rootfs) |
| `/usr/lib/kata-cache/meta_store.json` | image-rs reference database (in squashfs, survives reboots) |
| `/run/kata-containers/image/layers/0…N` | writable tmpfs with read-only bind mounts from squashfs |
| `/run/kata-containers/image/meta_store.json` | copy of meta_store.json for CDH (on tmpfs, bind-mounted onto itself) |
| `/usr/local/bin/confidential-data-hub` | CDH daemon built from `GC_REF` (embedded image cache support) |
| `/usr/local/bin/kata-image-cache-setup` | boot script: binds layer dirs, then installs meta_store.json |
| `/usr/lib/systemd/system/kata-image-cache.service` | systemd unit (enabled only in embedded profile) |

---

## How to Build

### Prerequisites

- Docker with `insecure-builder` configured for both `security.insecure` and
  `network.host` (quay.io pull during image-puller stage needs host network):

```bash
docker buildx rm insecure-builder 2>/dev/null || true
docker buildx create \
  --driver-opt image=moby/buildkit:master \
  --name insecure-builder \
  --buildkitd-flags '--allow-insecure-entitlement security.insecure \
                     --allow-insecure-entitlement network.host'
```

- Standard binaries must be built first (populates `resources/binaries-tree/`):

```bash
cd src/cloud-api-adaptor/podvm
make podvm-binaries
```

### Build the embedded image

```bash
cd src/cloud-api-adaptor/podvm

EMBEDDED_IMAGE="quay.io/bpradipt/kata-vm-image:7may" \
make image-embedded

# debug variant (adds the debug skeleton, e.g. sshd)
EMBEDDED_PROFILE=debug make image-embedded
```

Output:
```
build/system.raw                         (2.3 GB raw disk)
build/podvm-ubuntu-amd64-embedded.qcow2  (1.8 GB compressed qcow2)
```

### Makefile variables

| Variable | Default | Description |
|---|---|---|
| `EMBEDDED_IMAGE` | `docker.io/library/nginx:latest` | OCI image to pre-cache |
| `EMBEDDED_PROFILE` | `production` | mkosi profile combined with the `embedded` profile (`production` or `debug`) |
| `GC_REPO` | `https://github.com/bpradipt/guest-components.git` | guest-components repository |
| `GC_REF` | pinned commit SHA | guest-components commit with the image-rs embedded image cache |

`image-embedded` is not supported on s390x.

---

## Enabling the cache

The embedded image cache is opt-in in CDH.  Enable it in the pod's initdata
`cdh.toml`, which CAA writes to `/run/peerpod/cdh.toml`:

```toml
[image]
enable_embedded_image_cache = true
```

Without this setting, CDH ignores `reference_db` and pulls from the registry.
Because the setting is part of initdata, it is covered by attestation.

---

## Security notes

- **Signature verification.** When an image security policy is configured,
  cached images are checked against it like registry pulls.  The check covers
  the manifest digest recorded in `meta_store.json`; the layer contents are not
  re-hashed at runtime.  The integrity of the cache comes from the dm-verity
  protected rootfs that carries it.
- **Confidentiality.** dm-verity protects integrity only.  The embedded layers
  are stored decrypted in the podvm disk image and can be read by anyone with
  access to the image.  Do not embed images that contain secrets.  Images with
  encrypted layers are never recorded in `reference_db`, so the build fails for
  them.
- **Tags.** An embedded tag is served from the cache for the life of the VM
  and is not re-resolved against the registry, even with
  `imagePullPolicy: Always`.  Rebuild the podvm image to pick up a new tag.

---

## Running a Pod

### Cluster-side requirements

The embedded podvm UKI bundles a 62.6 MB compressed initrd.  UEFI needs at
least ~4 GB of RAM to load it (256 MB causes `EFI_OUT_OF_RESOURCES`).  Set
the pod's memory request/limit to 4 Gi, which CAA passes directly to the VM:

```yaml
resources:
  requests:
    memory: "4Gi"
  limits:
    memory: "4Gi"
```

### One-time worker-node configuration

After cluster setup, increase two timeouts on the worker node so long VM boot
times do not cause premature failures:

```bash
# 1. kata-remote dial_timeout (default 30 s — too short for 4-min boot)
sudo sed -i 's/dial_timeout = [0-9]*/dial_timeout = 600/' \
  /opt/kata/share/defaults/kata-containers/configuration-remote.toml

# 2. kubelet runtimeRequestTimeout (default 2 min)
# Edit /var/lib/kubelet/config.yaml and set:
#   runtimeRequestTimeout: 10m
# then restart kubelet:
sudo systemctl restart kubelet
```

### Example pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: embedded-image-test
spec:
  runtimeClassName: kata-remote
  containers:
  - name: test
    image: quay.io/bpradipt/kata-vm-image:7may   # the embedded image
    command: ["sh", "-c", "echo 'running from embedded cache' && sleep 300"]
    resources:
      requests:
        memory: "4Gi"
      limits:
        memory: "4Gi"
  restartPolicy: Never
```

### Verified boot timeline (libvirt KVM, 4 GB VM, 2.3 GB squashfs)

| Time | Event |
|---|---|
| T+0 s | CAA creates the VM (COW overlay on podvm-base.qcow2) |
| T+20 s | VM ready, APF connects to worker node |
| T+26 s | CreateSandbox completes |
| T+27 s | CreateContainer — CDH resolves image from reference_db, overlay mounted |
| T+28 s | StartContainer — container running, output confirmed |

---

## End-to-End Test Results (2026-06-14)

**Status**: ✅ WORKING — container starts and runs from embedded cache.

### Verified timeline (libvirt, 4 GB VM, 2.3 GB squashfs)

| Time | Event |
|---|---|
| T+0 s | CAA creates VM (COW overlay on podvm-base.qcow2) |
| T+20 s | VM created, APF connects |
| T+27 s | CreateContainer — CDH finds image in reference_db, overlay mounted |
| T+28 s | StartContainer — container prints "Container running!" |

CDH resolves `quay.io/bpradipt/kata-vm-image:7may` from the embedded
reference_db on first request (~13 s vs a full network pull of 700 MB).

### Root cause of the previous "Failed to roll back when unpacking" error

The original design mounted the cache read-only directly at
`/run/kata-containers/image/layers`.  Any CDH code path that tried to create a
new layer directory at that path hit EROFS (read-only filesystem).  When CDH
then tried to roll back via `remove_dir_all` on the directory that was never
created, it got ENOENT — producing the opaque error message.

**Fix**: bind-mount each cached layer directory onto a **writable tmpfs** layer
store (see the bind-mount design above).  The layer store path remains writable
so CDH can create new layer directories for images not in the embedded cache,
while pre-cached layers are exposed read-only via individual bind mounts.

---

## Files Added / Modified

### New files

| File | Purpose |
|---|---|
| `Dockerfile.mkosi.embedded` | Multi-stage Dockerfile (cdh-builder → image-puller → mkosi-builder) |
| `mkosi.images/system/mkosi.profiles/embedded.conf` | Sets `EMBEDDED_IMAGE_CACHE=true` env for finalize script |
| `mkosi.images/system/mkosi.skeleton/usr/lib/systemd/system/kata-image-cache.service` | Systemd unit (enabled only in embedded profile) |
| `mkosi.images/system/mkosi.skeleton/usr/local/bin/kata-image-cache-setup` | Boot script: copies meta_store.json, bind-mounts cached layers |
| `mkosi.images/system/mkosi.skeleton/usr/lib/systemd/system/kata-agent.service.d/10-image-cache.conf` | Soft `Wants=/After=kata-image-cache.service` |
| `mkosi.images/system/mkosi.skeleton/usr/lib/systemd/system/confidential-data-hub.service.d/10-image-cache.conf` | Same for CDH |
| `.dockerignore` | Excludes `build/`, `mkosi.cache/`, `mkosi.workspace/` from the Docker build context |

### Modified files

| File | Change |
|---|---|
| `Makefile` | Added `image-embedded` target + `EMBEDDED_IMAGE`, `EMBEDDED_PROFILE`, `GC_REPO`, `GC_REF` vars |
| `mkosi.images/system/mkosi.finalize.chroot` | `systemctl enable kata-image-cache.service` when `EMBEDDED_IMAGE_CACHE=true` |

`Dockerfile.mkosi.embedded` raises the root-verity hash partition to 256M (up
from 64M) in its own copy of the mkosi tree — the 1.5 G squashfs produces a
~104 M dm-verity hash tree.  Regular podvm images keep the default size.

---

## Build Bugs Fixed

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| 1 | Binary path not found in COPY | Cargo workspace root is `/guest-components/target/`, not inside the sub-crate | Save to `/cdh-daemon` and `/cdh-oneshot` at container root |
| 2 | CDH daemon binary overwritten | `ONE_SHOT=true` renames `cdh-oneshot → confidential-data-hub` in `target/` | Save daemon before running `ONE_SHOT=true` |
| 3 | `EINVAL` on overlay mount in BuildKit | BuildKit uses overlay2; overlay upper-dir can't sit on another overlay | `mount -t tmpfs tmpfs /run/kata-containers` before running cdh-oneshot |
| 4 | `error sending request (https://quay.io/...)` | BuildKit container can't reach quay.io by default | `RUN --network=host`; add `network.host` entitlement to insecure-builder |
| 5 | Verity partition too small | mkosi pre-sizes disk from `SizeMinBytes`; 1.5 G squashfs needs ~104 M hash tree | `SizeMaxBytes=256M` in the embedded build |
| 6 | VM won't boot — `EFI_OUT_OF_RESOURCES` | UKI carries 62.6 MB initrd; UEFI needs 4 GB+ RAM to load it | Pod spec: `memory: "4Gi"` |
| 7 | `dial_timeout exceeded` | kata-remote dial_timeout defaults to 30 s; VM boot takes ~4 min | Set `dial_timeout = 600` in `configuration-remote.toml` |
| 8 | Sandbox killed at ~2 min | kubelet `runtimeRequestTimeout` defaults to 2 min | Set `runtimeRequestTimeout: 10m` in kubelet config |
| 9 | `CDH overlay snapshot blocked` | overlay-over-readonly triggers overlay-on-overlay kernel restriction | Bind-mount individual layers from squashfs onto writable tmpfs layer store |
| 10 | `kata-agent` delayed by minutes | `cp -a` of large layer dirs to tmpfs blocked kata-agent startup | Direct bind-mount completes instantly |
| 11 | `Failed to decode layer data stream: Failed to roll back when unpacking` | Read-only mount at CDH layer store path → `create_dir_all` fails (EROFS) → rollback `remove_dir_all` fails (ENOENT) | Bind-mount approach: layer store is writable tmpfs, pre-cached layers bind-mounted from squashfs |
