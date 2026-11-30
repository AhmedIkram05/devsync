# ===== Build Stage =====
# Digest-pinned: node:26-alpine resolved to 26.12.0.
FROM node:26.13.1-alpine@sha256:6bd9ab43c0ec0190ca7b2d193906cb8b7edf6e7f4afa43ddeccd6452710bffb5 AS build

# Pull patched alpine packages (openssl, expat, libpng, etc. — Trivy gate)
RUN apk upgrade --no-cache

WORKDIR /app

# Copy dependency manifests first for layer caching
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --no-audit --no-fund

# Copy source and build
COPY . .
ARG REACT_APP_SOCKET_TRANSPORT
ENV REACT_APP_SOCKET_TRANSPORT=${REACT_APP_SOCKET_TRANSPORT:-polling}
RUN npm run build

# ===== Production Serve Stage =====
# Digest-pinned: nginx:1.29-alpine resolved to 1.29.8.
FROM nginx:1.31.10-alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae

# Pull patched alpine packages (openssl, expat, libpng, etc. — Trivy gate)
RUN apk upgrade --no-cache

# Hand the runtime dirs to the unprivileged nginx user (uid 101 — the same uid
# the k8s Deployment forces). The entrypoint's envsubst writes the processed
# template into /etc/nginx/conf.d and nginx needs writable cache/run paths;
# k8s mounts emptyDirs over them, this keeps the image self-sufficient
# standalone (docker compose / docker run).
# /run is listed explicitly: on Alpine /var/run is a symlink to /run, and
# `chown -R` does not traverse a symlink passed as an argument, so chowning
# only /var/run leaves the real directory root-owned and nginx cannot write its
# pid file (/run/nginx.pid) — `nginx -t` then fails with EACCES.
RUN chown -R nginx:nginx /var/cache/nginx /var/run /run /etc/nginx/conf.d /usr/share/nginx/html

# Copy built assets from build stage
COPY --from=build /app/dist /usr/share/nginx/html

# Nginx config template — processed by nginx entrypoint via envsubst
# to substitute ${API_UPSTREAM} at container start
COPY nginx.conf.template /etc/nginx/templates/default.conf.template

EXPOSE 80

# API_UPSTREAM defaults to the Docker Compose backend service
ENV API_UPSTREAM=http://backend:8000

# Resolver for runtime proxy_pass lookups. Docker built-in DNS default;
# the k8s FE Deployment overrides to GKE node-local DNS 169.254.20.10
# (127.0.0.11 does not exist inside a pod) in frontend-deployment.yaml.
ENV NGINX_RESOLVER=127.0.0.11

USER nginx

CMD ["nginx", "-g", "daemon off;"]
