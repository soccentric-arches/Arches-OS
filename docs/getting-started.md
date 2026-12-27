# Getting started with Arches-OS

## Prerequisites

- Make and Docker.
- A board name from `kas/boards/` (default `jetson-agx-orin-devkit`).
- Network access and ample disk space for a Yocto build.

## Build

```sh
make build BOARD=jetson-agx-orin-devkit
make sdk
make swu       # OTA package
```

## Run

The output is an image, not a program. Flash it to removable media:

```sh
make flash DEVICE=/dev/sdX
```

## Test

```sh
make test      # build prerequisites and board configs
make lint      # Makefile and kas YAML
make validate
```

## Troubleshooting

- `make flash` writes to the block device named by `DEVICE`; check the device name first.
