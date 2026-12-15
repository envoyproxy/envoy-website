FROM envoyproxy/envoy-build:devtools-v0.2.8@sha256:afd930a5a3dd5a600ccd114723d690a8d5ec4accb861bef1eae0d2fc2500a3c0 AS build


FROM build AS live
RUN apt-get update -qq \
    && apt-get -qq install -y --no-install-recommends inotify-tools \
    && rm -rf /var/lib/apt/lists/*
