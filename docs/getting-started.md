# Getting started

## Prerequisites

- `make` and Docker usable without sudo (`make setup` checks this).
- `../Pinnacle-HAL` beside this repository (the Makefile fetches it if missing).

## Build

```bash
make build
```

## Run

Build and start a debug server with `.env` loaded (needs a host CMake toolchain):

```bash
./scripts/run_dev.sh
```

## Test

```bash
make test
```

## Troubleshooting

- The migration test is skipped when `PINNACLE_TEST_DSN` is absent.
