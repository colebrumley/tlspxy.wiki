#Build
###Using `go get`
Using `make` is the preferred build method, however the repo is _technically_ `go get` compatible. If you have [Go](golang.org) installed and configured correctly, you can install `tlspxy` with `go get github.com/colebrumley/tlspxy`.

There are some caveats to this method though. `go get` will **not** produce a statically linked binary and no version or commit information will be defined since those values are injected at build time.

###Using `make`
To build a statically linked binary for the current OS and architecture, run `make`.

Use `make docker` to build a docker image.  The build uses [`golang:latest`](https://hub.docker.com/_/golang/) from Docker Hub to build a statically-linked 64-bit linux binary, then uses that binary for the container image.