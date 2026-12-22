# syntax=docker/dockerfile:1

# Build on the runner's native platform and cross-compile for the target one:
# the binary is pure Go (CGO_ENABLED=0, SQLite through modernc.org/sqlite), so
# no emulation is needed for multi-arch images.
FROM --platform=$BUILDPLATFORM golang:1.27-alpine AS build

RUN apk add --no-cache libcap

WORKDIR /src

COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download

COPY . .

ARG TARGETOS
ARG TARGETARCH
ARG VERSION=dev

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -trimpath -ldflags="-s -w -X main.version=${VERSION}" -o /out/hookd ./cmd/hookd \
 # Let the non-root user bind 53, 80, 443 and 25, including with --network host
 # where Docker's unprivileged-port sysctl does not apply.
 && setcap cap_net_bind_service=+ep /out/hookd \
 # Data directory (certificates, long-lived SQLite database), owned by the
 # runtime user so named volumes mounted there inherit the ownership.
 && mkdir -p /out/var/lib/hookd/certs

FROM gcr.io/distroless/static-debian12:nonroot

LABEL org.opencontainers.image.title="hookd" \
      org.opencontainers.image.description="DNS, HTTP(S) and SMTP interaction capture server" \
      org.opencontainers.image.source="https://github.com/JoshuaMart/Hookd" \
      org.opencontainers.image.licenses="MIT"

COPY --from=build /out/hookd /usr/local/bin/hookd
COPY --from=build --chown=nonroot:nonroot /out/var/lib/hookd /var/lib/hookd
# Default configuration: every key can be overridden with a HOOKD_* variable
# (e.g. HOOKD_SERVER_DOMAIN), or replaced by mounting a file over it.
COPY --chown=nonroot:nonroot config.example.yaml /etc/hookd/config.yaml

USER nonroot:nonroot

VOLUME ["/var/lib/hookd"]

EXPOSE 53/udp 53/tcp 80/tcp 443/tcp 25/tcp

ENTRYPOINT ["/usr/local/bin/hookd"]
CMD ["--config", "/etc/hookd/config.yaml"]
