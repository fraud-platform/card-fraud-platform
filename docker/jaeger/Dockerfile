FROM golang:1.27-bookworm@sha256:ce59b41415e2524ae99926fe1f37ce48ba8c194dcbd2a56a65436cdcefa2bd34 AS build
WORKDIR /src
RUN git clone --depth=1 --branch v2.23.0 https://github.com/jaegertracing/jaeger.git . \
    && test "$(git rev-parse HEAD)" = d723f91447f29a345c288f37eb8d1ce7807bc0be

# Rebuild the release with the patched Collector configuration and networking modules.
RUN go get go.opentelemetry.io/collector/config/configgrpc@v1.72.0 \
    go.opentelemetry.io/collector/config/confighttp@v1.72.0 \
    golang.org/x/net@v0.63.0

RUN curl -fLsS https://github.com/jaegertracing/jaeger-ui/releases/download/v2.23.0/assets.tar.gz -o /tmp/ui.tar.gz \
    && echo '67ba4100efe0c24f59a776e2e843eae39a4a5b1b8ee6f141e9a6801c8e51141c  /tmp/ui.tar.gz' | sha256sum -c - \
    && mkdir -p jaeger-ui \
    && tar -xzf /tmp/ui.tar.gz -C jaeger-ui packages/jaeger-ui/build \
    && make build-ui \
    && CGO_ENABLED=0 go build -trimpath \
        -ldflags "-X github.com/jaegertracing/jaeger/internal/version.latestVersion=v2.23.0-platform.1 -X github.com/jaegertracing/jaeger/internal/version.commitSHA=$(git rev-parse HEAD)" \
        -o /jaeger ./cmd/jaeger

FROM cr.jaegertracing.io/jaegertracing/jaeger:2.23.0@sha256:3823829974ccfc2485d2e48b165579091f32295022ae80ca49704e2f4834116e
USER root
RUN apk upgrade --no-cache
COPY --from=build /jaeger /cmd/jaeger/jaeger-linux
USER 10001:10001
