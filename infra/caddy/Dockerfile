# syntax=docker/dockerfile:1
# Image du bord Caddy : la PWA est construite ici, jamais sur l'hôte, pour que l'image
# se reconstruise à l'identique partout. Contexte : racine du dépôt (seul web/ est envoyé,
# voir Dockerfile.dockerignore). Images de base épinglées par empreinte (AD-28).

# --- Étape de construction : npm ci depuis package-lock.json, puis vite build.
FROM node:26.14.0-trixie-slim@sha256:0266f6c9d930c7e62881a56f737231ea23fc02b0e96703da0784a09032f71389 AS pwa

WORKDIR /web
COPY web/package.json web/package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --no-audit --no-fund
COPY web/ ./
RUN npm run build

# --- Étape d'exécution : Caddy et la PWA construite (le Caddyfile est monté par Compose).
FROM caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0

COPY --from=pwa /web/dist /srv/pwa
