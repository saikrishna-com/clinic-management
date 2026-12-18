FROM node:22-bookworm-slim AS build

WORKDIR /app

COPY services/web/package*.json ./services/web/

WORKDIR /app/services/web

RUN npm ci

COPY services/web/ ./

RUN npm run build

FROM nginx:1.28-alpine

COPY services/web/nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/services/web/dist /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1
