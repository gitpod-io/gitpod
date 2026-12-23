# Copyright (c) 2022 Gitpod GmbH. All rights reserved.
# Licensed under the GNU Affero General Public License (AGPL).
# See License.AGPL.txt in the project root for license information.

FROM cgr.dev/chainguard/wolfi-base:latest@sha256:cc7d4006ee760d035bbfb8475cabbed324d2ee400bfce8972742a318608d31fd as compress

RUN apk add brotli gzip curl

# Gitpod CLI and Local App — use a dedicated directory to avoid copying
# system binaries (e.g. glibc's ldconfig) into the final image.
COPY components-local-app--app-with-manifest/bin/* /app-bin/

RUN for FILE in `ls /app-bin/gitpod-local-companion*`;do \
  gzip -v -f -9 -k "$FILE"; \
  done

RUN mkdir -p static/code
RUN curl -o static/code/marketplace.json "https://raw.githubusercontent.com/EclipseFdn/publish-extensions/d9a7cc2d486ca881e9df310324f9752f48156283/extension-control/extensions.json"

FROM golang:1.26.9-alpine AS caddy-builder
RUN apk add --no-cache ca-certificates git libcap \
  && go install github.com/caddyserver/xcaddy/cmd/xcaddy@v0.4.5
ENV XCADDY_SKIP_CLEANUP=1
ENV XCADDY_SETCAP=1
RUN xcaddy build v2.11.9 --output /caddy

FROM caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0

# Keep runtime packages current and remove the unused curl client inherited from Caddy.
RUN apk upgrade --no-cache libssl3 libcrypto3 zlib \
  && apk upgrade --no-cache \
  && apk del curl

COPY --from=caddy-builder /caddy /usr/bin/caddy
COPY conf/Caddyfile /etc/caddy/Caddyfile
COPY static /www/
COPY --from=compress /static /www
COPY --from=compress /app-bin /www/static/bin
