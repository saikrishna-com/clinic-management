FROM node:22-bookworm-slim

WORKDIR /app/services/api

COPY services/api/package*.json ./

RUN npm ci --omit=dev && npm cache clean --force

COPY --chown=node:node services/api/src ./src

ENV NODE_ENV=production
ENV PORT=4000

EXPOSE 4000

USER node

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:4000/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["npm", "start"]
