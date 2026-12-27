# Getting started

## Prerequisites

- Docker 20.10+
- GNU Make 4.0+
- curl
- bmaptool (for `make flash`)

## Build

```sh
make image
make sdk
make swu
```

## Run

Flash the image to the device given by `DEVICE` (this overwrites it):

```sh
make flash DEVICE=/dev/sdX
```

## Test

No unit tests. `make test-wiring` builds only the instrumentation recipe as a quick check.

## Troubleshooting

No known issues recorded.
