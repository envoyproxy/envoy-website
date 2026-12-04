FROM envoyproxy/envoy-build:devtools-v0.2.6@sha256:4481bdf19efae2c0bfe78e697ff2ee94647466a719a971bd31d16cc78144e110 AS build


FROM build AS live
RUN apt-get update -qq \
    && apt-get -qq install -y --no-install-recommends inotify-tools \
    && rm -rf /var/lib/apt/lists/*
