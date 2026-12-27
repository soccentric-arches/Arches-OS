# Arches-OS

## Overview

Arches-OS is the Yocto/Kas repository that assembles the Linux image, SDK and OTA packages for Arches NVIDIA Jetson boards. Builds run in a Docker container on a development host.

## How it fits

![How Arches-OS fits in](docs/diagrams/system.drawio.svg)

Arches-OS includes the meta-arches layer (`kas/repos/meta-arches.yaml`), which brings the Arches applications into the image.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
