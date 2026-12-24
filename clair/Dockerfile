# Clair, with one line of its library, claircore, changed (no-root-component.patch).
# readme.md says why, and when this image can go.
#
# The base is upstream's own build, and CLAIR and CLAIRCORE are the commits it was
# built from, which `clairctl --version` in it names.
ARG BASE=quay.io/projectquay/clair:nightly-2026-12-23@sha256:9f0806317526fd197027189158d327c17f8d0e8f3e2db6f9847fbaf569f8d8d5

FROM golang:1.26-bookworm AS build
ARG CLAIR=3883aeb6aac432132282f0e39ee17ffcf46e51f0
ARG CLAIRCORE=9c4bd6e843fe
WORKDIR /src
COPY no-root-component.patch .
RUN git clone -q https://github.com/quay/claircore && \
    git -C claircore checkout -q "${CLAIRCORE}" && \
    git -C claircore apply ../no-root-component.patch && \
    cd claircore && go test ./java/bom ./java/jar
RUN git clone -q https://github.com/quay/clair && \
    cd clair && git checkout -q "${CLAIR}" && \
    go mod edit -replace github.com/quay/claircore=/src/claircore && \
    go mod tidy && \
    CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X 'github.com/quay/clair/v4/cmd.Version=$(git rev-parse --short HEAD) with no-root-component.patch'" -o /out/ ./cmd/clair ./cmd/clairctl

FROM ${BASE}
COPY --from=build /out/clair /out/clairctl /usr/bin/
