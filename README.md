# Vela-OS

## Overview

Vela-OS builds the Yocto images for Vela with kas inside Docker, for the Qualcomm QCS6490 RB3 Gen 2 by default. It also produces SDKs and SWUpdate packages for over-the-air updates.

## How it fits

![How Vela-OS fits in](docs/diagrams/system.drawio.svg)

Its kas configuration includes the meta-vela layer and the Yocto layer from Vela-Instrumentation.

## Getting started

See [Getting started](docs/getting-started.md).
The earlier README is kept in [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
