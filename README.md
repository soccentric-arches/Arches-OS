# Arches-OS

Yocto build system for the Arches Linux image on NVIDIA Jetson Orin.

Arches-OS uses [kas](https://kas.readthedocs.io) in a Docker container to build flashable images, cross-compilation SDKs and over-the-air (OTA) update packages for eleven Jetson Orin configurations. Your host needs Docker and Make, not a Yocto setup.

## Features

- Production and validation images from one command
- Jetson AGX Orin, Orin NX and Orin Nano support
- A/B system slots with OTA updates through SWUpdate
- Build switches for AI compute, camera, power and container support in `kas/common.yaml`
- All external layers pinned to a commit
- SDK and extensible SDK (eSDK), as installers or Docker images
- `make build-all` builds every board and reports the result

## Status

The build configuration is complete, but no build, boot or update result on real hardware is recorded in this repository. Treat images as development builds and test boot, update and rollback on your board.

## Supported boards

| Board | Hardware | Storage |
|---|---|---|
| `jetson-agx-orin-devkit` (default) | AGX Orin developer kit | `mmcblk0` |
| `jetson-agx-orin-devkit-industrial` | AGX Orin Industrial on the developer kit | `mmcblk0` |
| `p3737-0000-p3701-0004` | AGX Orin 32GB, P3737 carrier | `mmcblk0` |
| `p3737-0000-p3701-0005` | AGX Orin 64GB, P3737 carrier | `mmcblk0` |
| `jetson-orin-nano` | Orin Nano developer kit | SD card (`mmcblk1`) |
| `jetson-orin-nano-devkit-nvme` | Orin Nano developer kit | NVMe |
| `p3768-0000-p3767-0000` | Orin NX 16GB, P3768 carrier | NVMe |
| `p3768-0000-p3767-0001` | Orin NX 8GB, P3768 carrier | NVMe |
| `p3768-0000-p3767-0003` | Orin Nano 8GB, P3768 carrier | NVMe |
| `p3768-0000-p3767-0004` | Orin Nano 4GB, P3768 carrier | NVMe |
| `p3509-a02-p3767-0000` | Orin NX 16GB, P3509-A02 carrier | NVMe |

Storage is the device that the partition layout is written for.

## Quick start

You need:

- A Linux host with Docker (usable without `sudo`), GNU Make, Git and curl
- `bmaptool` to flash the image (package `bmap-tools` on Ubuntu)
- Plenty of free disk space: a Yocto build can take 100 GB or more
- Network access; the first build downloads all sources and takes hours
- A card or disk of 32 GB or more

```bash
git clone https://github.com/soccentric-arches/Arches-OS.git
cd Arches-OS
make setup          # check Docker and add missing plugins
make build jetson-agx-orin-devkit
```

Find the name of your card or disk with `lsblk`, then write the production image to it. **This erases the device.**

```bash
make flash jetson-agx-orin-devkit DEVICE=/dev/sdX
```

Images are also copied to `deploy/images/jetson-agx-orin-devkit_<timestamp>/`.

## Images

| Image | Use |
|---|---|
| `arches-image-production` | For products; no validation client |
| `arches-image-ivv` | Adds Arches-Client for verification and validation |

Both images include Arches-HAL, WebConfig and Instrumentation. `make build` builds both. To build one, add `IMAGE_TARGET=arches-image-production`.

### Logging in

The `arches` account has no usable password by default, and `root` is locked. Set `ARCHES_USER_PASSWORD_HASH` or `ARCHES_SSH_AUTHORIZED_KEYS` in the kas configuration to enable login.

### Disk layout

| # | Label | Size | Purpose |
|---|---|---|---|
| 1 | `boot` | 256 MiB | Kernel, device tree and boot configuration |
| 2 | `rootfs-a` | 8 GiB | System slot A, active after flashing |
| 3 | `rootfs-b` | 8 GiB | System slot B, written by updates |
| 4 | `pst` | 3 GiB | Persistent settings, kept by updates |
| 5 | `home` | 512 MiB | User data, kept by updates |

## OTA updates

Build the image first; `make swu` packages the existing build.

```bash
make build
make swu SWU_VERSION=1.2.3
```

The package is copied to `deploy/swu/<board>_<timestamp>/`. To sign it, create a key pair after the first build has checked out the layer:

```bash
./scripts/generate-swu-keys.sh
```

The private key is written to `meta/meta-arches/swupdate/keys/swupdate-private.pem`. Never commit it. Without a key, `make swu` warns and packs an unsigned update. With `ARCHES_SECURE_BOOT=1` a missing key is an error.

## Commands

| Command | Purpose |
|---|---|
| `make build jetson-agx-orin-devkit` | Build and deploy the images (`make image` is the same) |
| `make rebuild-image jetson-agx-orin-devkit` | Clean the image recipe and build again |
| `make shell jetson-agx-orin-devkit` | Open a BitBake shell in the build container |
| `make sdk jetson-agx-orin-devkit` | Build the SDK installer into `deploy/sdk/` |
| `make esdk jetson-agx-orin-devkit` | Build the eSDK installer into `deploy/esdk/` |
| `make sdk-image jetson-agx-orin-devkit` | Build the SDK and a Docker image that contains it |
| `make build-all` | Build image, SDK and eSDK for every board |
| `make clean` | Remove `build/` |
| `make clean-all` | Remove `build/`, `cache/` and `deploy/`, including finished images |
| `make help` | List every target |

The board name is optional and defaults to `jetson-agx-orin-devkit`. `make completion` adds tab completion to Bash.

## Testing

```bash
make test       # Docker and curl are installed, every board file names a machine
make lint       # Makefile and kas YAML
make validate   # quick validation gate
```

These check the build setup. They do not boot an image.

## Repository layout

| Path | Contents |
|---|---|
| `kas/` | Board files, shared configuration and layer pins |
| `docker/` | Build, SDK and eSDK containers |
| `scripts/` | Batch build, signing and shell completion |
| `feature/` | Feature and layout notes |

`build/`, `deploy/`, `cache/` and the checked-out layers are created by the build and are not committed.

## How it fits

![How Arches-OS fits in](docs/diagrams/system.drawio.svg)

The kas configuration pulls in [meta-arches](https://github.com/soccentric-arches/meta-arches) for the Arches image and applications, and [meta-tegra](https://github.com/OE4T/meta-tegra) for Jetson support.

## Documentation

- [Getting started](docs/getting-started.md)
- [Project summary and feature status](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
