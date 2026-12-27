# Pinnacle-Server

## Overview

Pinnacle-Server is the C++ backend for Pinnacle hardware-validation runs. It serves REST and SSE APIs and gRPC services, stores results in a database, and is built in Docker for x86.

## How it fits

![How Pinnacle-Server fits in](docs/diagrams/system.drawio.svg)

Pinnacle-Client connects to it over gRPC and Pinnacle-Dashboard calls its REST API. It generates gRPC code from the protos in Pinnacle-HAL.

## Getting started

See [Getting started](docs/getting-started.md).
Project background: [overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
