# Kestrel ISO

Builds the Kestrel live image: the graphical session you boot to try Kestrel and
to install it.

The live session is a full Kestrel desktop, not a text installer. The installer
writes the running system to the target disk by copying it, so the machine you
end up with is the machine you were just using. This is the casper/anaconda
model rather than the Arch package-by-package model: there is no second
definition of "what Kestrel is" to drift from the one you tested, and no package
repository has to ride along on the medium.

The live image boots `linux-kestrel` (the stock Arch kernel is not in the
package set). It carries the hint bridge, `scx_kestrel` (the session default),
the shared foot server and the desktop defaults.

Published images live on the [releases page](https://github.com/kestrel-distro/iso/releases).
The current build is `kestrel-2026.12.06-0532-x86_64.iso` (5.46 GB); the first
public tag, `v0.1.0`, was cut on 04/12/2026.

## How an install works

- The ISO boots the Kestrel desktop as a dedicated `kestrel` live user
  (autologin, passwordless sudo, fish login shell).
- **Install Kestrel** is at the root of the Super+D menu. The configurator asks
  for keyboard, account, hostname, timezone and disk with plain numbered/text
  prompts, then installs.
- The wizard can install encrypted (default), unencrypted, into free space
  alongside another OS, or prepare the machine for another owner and defer
  account setup to first boot.
- The installer partitions (GPT: bios_grub + ESP + root), sets up LUKS2 + Btrfs
  subvolumes (`@`, `@home`, `@log`, `@pkg`), copies the live rootfs, runs the
  target setup in a chroot (locale, user, bootloader, initramfs) and reboots.
  Free-space mode installs only into the largest unpartitioned region, so an
  existing disk keeps its other partitions and filesystems untouched.
- The install log is written live to the VM host share
  (`/mnt/kestrel-host-logs/kestrel-install.log`) from the first prompt, so a
  freeze or a killed terminal leaves the last phase behind. On real hardware it
  stays at `/var/log/kestrel-install.log`.
- Nothing is installed from a network repository. Everything the installer
  needs is in the image; the live session may use the network only for optional
  hardware-specific packages.

## Creating the ISO

```bash
./bin/kestrel-iso-make                   # build /data/kestrel-iso/release/<name>.iso
./bin/kestrel-iso-make --local-source    # build from ../kestrel and ../kernel
./bin/kestrel-iso-make --local-source --no-boot-offer
./bin/kestrel-iso-make --vault ~/secret  # embed a portable vault
```

The builder runs `builder/build-iso.sh` inside an `archlinux/archlinux`
container. It upgrades the container, resolves the Arch package set from the
payload's `install/*.packages`, builds the AUR and source packages the payload
needs, downloads the bundled Node tarball, and assembles the squashfs and boot
loaders.

`--local-source` builds the payload from the sibling `../kestrel` checkout
(default when it exists) instead of cloning, mounts the sibling `../kernel`
checkout as `/kernel`, and ships its `bench/` harness under
`/usr/share/kestrel-bench/bench`. The live bench then never clones from GitHub.
`--no-cache` ignores the caches; `--no-boot-offer` skips the boot prompt;
`--dev` keeps the development shortcuts. The kernel source package is reused
when the recorded revision in the work directory matches the kernel repository
HEAD, so an unchanged kernel is not rebuilt.

Caches live under `~/.cache/kestrel/`: `pacman-pkg/` for Arch packages and
`aur-packages/` for AUR/source builds. They persist across runs; a complete
cache skips the corresponding build. A cold build takes about an hour; a warm
one lands in 12–25 minutes.

### Environment variables

| Variable | Meaning |
|---|---|
| `KESTREL_PATH` | Payload checkout used with `--local-source` (default `../kestrel`). |
| `KERNEL_PATH` | Kernel checkout mounted for the bench harness (default `../kernel`). |
| `KESTREL_INSTALLER_REPO` | GitHub payload repository (default `kestrel-distro/kestrel`). |
| `KESTREL_INSTALLER_REF` | Payload git ref (default `main`); ignored with `--local-source`. |
| `KESTREL_BUILD_DIR` | Heavy scratch directory (default `/data/kestrel-iso-build`). |
| `KESTREL_RELEASE_DIR` | ISO output directory (default `/data/kestrel-iso/release` when `/data` is writable, otherwise `release/`). |
| `KESTREL_VM_GL` | Set to `1` on `kestrel-iso-boot` to use `virtio-vga-gl`. |

## Verifying a build

```bash
./bin/kestrel-iso-verify            # newest ISO in the release dir
./bin/kestrel-iso-verify <iso>      # a specific image
./bin/kestrel-iso-verify --list     # only name the files that drifted
```

An image is only as good as the shell inside it: a build that raced a source
edit, or a release cut from an older work directory, boots a desktop that does
not match the tree it was built from. `kestrel-iso-verify` compares the shell
tree inside the image's squashfs with the checkout, so "are my fixes in the
image?" is one command instead of a boot.

## Testing the ISO

```bash
./bin/kestrel-iso-boot [--name NAME] [--ssh-port PORT|--no-ssh] [--reuse] <iso>
```

The helper installs `qemu-full` and `edk2-ovmf` if missing, creates a 20 GiB
scratch disk under `/data/kestrel-vm`, and boots under UEFI. It captures the
serial console, qemu log and a host 9p share in `~/.cache/kestrel/vm-logs/`; the
guest mounts the share at `/mnt/kestrel-host-logs`.

Each `--name` is a separate instance with its own disk (`kestrel-<name>.qcow2`),
OVMF vars and lock, so several VMs can run at once. The SSH forward picks the
first free port from 2222 upward and prints it; use `--ssh-port` to pin one or
`--no-ssh` to omit it. `--reuse` keeps the instance's disk, so a reboot keeps
whatever you did inside. Reusing the same name while it is running is refused
rather than resetting the disk.

| Flag / variable | Effect |
|---|---|
| `--grab hover\|click\|off` | how the window grabs pointer and keyboard (`KESTREL_VM_GRAB`, default `hover`) |
| `--input-passthrough` | hand a real keyboard and mouse to the guest through evdev, so host shortcuts such as SUPER+… reach the guest (`KESTREL_VM_INPUT`) |
| `KESTREL_VM_HEADLESS=1` | no display window at all: serial console plus screenshots through the guest |
| `KESTREL_VM_RES=1920x1080` | pin the virtual display resolution |
| `KESTREL_VM_VGA=std` | override the QEMU VGA device |

The VM display defaults to the 2D `virtio-vga` device. `virtio-vga-gl` routes 3D
through the host EGL driver and has crashed QEMU in `libnvidia-eglcore`; use
`KESTREL_VM_GL=1` only on a host where that path is known good.

### Paravirtual GPU probe (Path A)

This is not passthrough: virglrenderer/Venus translate guest GL/Vulkan to the
host GPU. It is enough to compare GPU-backed rendering with llvmpipe, but it
does not report real VRAM or passthrough latency. The GPU probe is opt-in:

```bash
# host share marker consumed at login
printf 'mode=gpu\npmode=all\n' > ~/.cache/kestrel/vm-logs/run-bench

./bin/kestrel-iso-boot --name gpu --gpu virgl --gpu-display egl-headless \
  /data/kestrel-iso/release/<image>.iso
```

`--gpu` accepts `virgl`, `venus`, `drm`, or `off`; `--gpu-display` accepts
`egl-headless`, `gtk`, or `sdl`. The guest writes `gpu-probe-*.log` to the host
share with `glxinfo`, `eglinfo`, `vulkaninfo`, `vkcube`, DRM details, and then
runs the normal package harness (`pmode`). `egl-headless` avoids the GTK/EGL
crash path; `gtk`/`sdl` are fallbacks. `bin/kestrel-gpu-trace-report` sums a
QEMU `virtio-gpu` trace into active virtual-GPU resource bytes when the probe
needs a second opinion.

Path A requires guest `mesa-utils`, `vulkan-tools`, and `vulkan-virtio`; the
live build includes them. Real GPU passthrough still requires taking the GPU
from the host and is not configured by this helper.

This is the only supported way to exercise an install: do not run the installer
against your own machine.

## Signing, releasing and flashing

```bash
./bin/kestrel-iso-sign [gpg-user] [iso]           # detached signature
./bin/kestrel-iso-release                          # build + sign + checksum
./bin/kestrel-iso-flash <iso>                      # write to USB (+ vault COW)
./bin/kestrel-iso-vault create|add|list|remove     # build and inject a vault
```

GitHub Releases caps an asset at 2 GB, so an image is published as numbered
`kestrel-<name>.iso.NN.part` files with `SHA256SUMS.parts` and an `ASSEMBLY.txt`
that records the order, sizes and the reassembled checksum:

```bash
cat kestrel-*.iso.0*.part > kestrel.iso
sha256sum -c kestrel.iso.sha256
```

A vault is built into an image at `/kestrel/vault.img`, on the ISO9660
filesystem outside the squashfs, by `--vault` at build time or by
`kestrel-iso-vault add` afterwards. The runtime side lives in
[`vault`](https://github.com/kestrel-distro/vault).

## Repository layout

| Path | Contents |
|---|---|
| `builder/build-iso.sh` | the in-container build |
| `configs/` | archiso profile, boot configs, live-only airootfs files (installer, configurator, live init, VM report) |
| `configs/airootfs/root/configurator` | the interactive answers wizard |
| `configs/airootfs/usr/local/bin/kestrel-install` | partitioning, copy, target setup, logging |
| `configs/airootfs/usr/local/lib/` | live init, target setup, host-log mount |
| `bin/` | `kestrel-iso-make`, `-boot`, `-verify`, `-sign`, `-release`, `-flash`, `-vault`, `kestrel-vm`, `kestrel-gpu-trace-report` |
| `archiso/` | vendored upstream archiso (submodule) |
| `release/` | fallback build output when `/data` is unavailable (ignored) |

## License

Released under the MIT License. See [LICENSE](LICENSE).
