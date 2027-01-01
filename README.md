# Vela-OS

Yocto build system for the Vela Linux image on Qualcomm QCS6490.

Vela-OS uses [kas](https://kas.readthedocs.io) in a Docker container to build flashable images, cross-compilation SDKs and over-the-air (OTA) update packages for the RB3 Gen 2 board. Your host needs Docker and Make, not a Yocto setup.

## Features

- Production and validation images from one command
- A/B system slots with OTA updates through SWUpdate
- SDK and extensible SDK (eSDK), as installers or Docker images

## Status

The build configuration is complete, but no build, boot or update result on real hardware is recorded in this repository. Treat images as development builds.

Known gaps:

- **Instrumentation is not in the image.** Its recipe does not list this board's machine (`qcom-armv8a`) as compatible.
- **Builds are not reproducible yet.** Only poky and meta-qcom are pinned to a commit; the other layers follow a branch, so two builds can use different sources.

## Supported boards

| Board | Yocto machine | Hardware |
|---|---|---|
| `vela` (default) | `qcom-armv8a` | Qualcomm QCS6490 RB3 Gen 2 |

Building accepts Qualcomm's proprietary firmware licence (`LICENSE_FLAGS_ACCEPTED` in `kas/common.yaml`).

## Quick start

You need:

- A Linux host with Docker (usable without `sudo`), GNU Make, Git and curl
- `bmaptool` to flash the image (package `bmap-tools` on Ubuntu)
- Plenty of free disk space: a Yocto build can take 100 GB or more
- Network access; the first build downloads all sources and takes hours
- A card or disk of 32 GB or more

```bash
git clone https://github.com/soccentric-vela/Vela-OS.git
cd Vela-OS
make setup          # check Docker and add missing plugins
make build vela
```

Find the name of your card or disk with `lsblk`, then write the production image to it. **This erases the device.**

```bash
make flash vela DEVICE=/dev/sdX
```

Images are also copied to `deploy/images/vela_<timestamp>/`.

The build is set to 16 parallel jobs. On a smaller host, lower `BB_NUMBER_THREADS` and `PARALLEL_MAKE` in `kas/common.yaml`.

## Images

| Image | Use |
|---|---|
| `vela-image-production` | For products; no validation client |
| `vela-image-ivv` | Adds Vela-Client for verification and validation |

Both images include Vela-HAL, WebConfig and an SSH server. `make build` builds both. To build one, add `IMAGE_TARGET=vela-image-production`.

### Logging in

The `vela` account is locked and has no password. Add an SSH key to log in.

### Disk layout

| # | Label | Size | Purpose |
|---|---|---|---|
| 1 | `boot` | 512 MiB | Kernel, device tree and boot configuration |
| 2 | `rootfs-a` | 8 GiB | System slot A, active after flashing |
| 3 | `rootfs-b` | 8 GiB | System slot B, written by updates |
| 4 | `home` | 512 MiB | User data, kept by updates |

## OTA updates

`make swu` rebuilds the image and packs it as `deploy/swu/<board>_<timestamp>/<board>-<version>.swu`. Set the version with `SWU_VERSION=`; the default is a timestamp.

To sign updates, create a key pair after the first build has checked out the layer:

```bash
./scripts/generate-swu-keys.sh
```

This writes the private key to `meta/meta-vela/swupdate/keys/swupdate-private.pem` and the public key into the layer. Never commit the private key. Without it, `make swu` prints a warning and packs an unsigned update.

## Commands

| Command | Purpose |
|---|---|
| `make build vela` | Build and deploy the images (`make image` is the same) |
| `make rebuild-image vela` | Clean the image recipe and build again |
| `make shell vela` | Open a BitBake shell in the build container |
| `make sdk vela` | Build the SDK installer into `deploy/sdk/` |
| `make esdk vela` | Build the eSDK installer into `deploy/esdk/` |
| `make sdk-image vela` | Build the SDK and a Docker image that contains it |
| `make clean` | Remove `build/` |
| `make clean-all` | Remove `build/` and the download and build caches |
| `make help` | List every target |

The board name is optional and defaults to `vela`. `make completion` adds tab completion to Bash.

## Testing

There is no automated test suite here; `make test` and `make lint` only print a notice. `make test-wiring` is expected to fail until the Instrumentation recipe supports this board.

## Repository layout

| Path | Contents |
|---|---|
| `kas/` | Board file, shared configuration and layer sources |
| `docker/` | Build, SDK and eSDK containers |
| `scripts/` | Update signing |
| `feature/` | Feature and layout notes |

`build/`, `deploy/`, `cache/` and the checked-out layers are created by the build and are not committed.

## How it fits

![How Vela-OS fits in](docs/diagrams/system.drawio.svg)

The kas configuration pulls in [meta-vela](https://github.com/soccentric-vela/meta-vela) for the Vela image and applications, [meta-qcom](https://github.com/qualcomm-linux/meta-qcom) for board support, and the Yocto layer from [Vela-Instrumentation](https://github.com/soccentric-vela/Vela-Instrumentation).

## Documentation

- [Getting started](docs/getting-started.md)
- [Project summary and feature status](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
