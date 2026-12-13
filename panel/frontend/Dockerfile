# Build context is the REPOSITORY ROOT, not panel/frontend: the build stages
# scripts/install-agent.sh into the served files.
#   docker build -f panel/frontend/Dockerfile .
FROM --platform=$BUILDPLATFORM node:22-alpine AS builder
WORKDIR /app/panel/frontend
COPY panel/frontend/package.json panel/frontend/package-lock.json ./
RUN npm ci
COPY scripts/install-agent.sh /app/scripts/
COPY panel/frontend/ ./
RUN npm run build

FROM nginx:alpine
# The host agent's socket is 0660 root:www-data, and www-data is gid 33 on
# Debian/Ubuntu. Workers need that gid to proxy /agent/. (On RHEL-likes the group
# is the host's `nginx`; build with its gid instead.)
ARG AGENT_SOCKET_GID=33
RUN addgroup -g ${AGENT_SOCKET_GID} agentsock && addgroup nginx agentsock
COPY --from=builder /app/panel/frontend/dist /usr/share/nginx/html
COPY panel/frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY panel/frontend/nginx-proxy.conf /etc/nginx/dockpanel-locations/proxy.conf
EXPOSE 80
