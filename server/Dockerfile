# Image de l'API AppMuscu (multi-stage)
#  - deps    : toutes les dépendances + génération du client Prisma
#  - migrate : lance "prisma migrate deploy" (utilisée par docker-compose)
#  - runtime : image finale, dépendances de production uniquement

FROM node:20-alpine AS deps
# Prisma a besoin d'OpenSSL, absent par défaut de l'image Alpine
RUN apk add --no-cache openssl
WORKDIR /app
COPY package.json package-lock.json ./
COPY prisma ./prisma/
# Installe aussi le CLI prisma (devDependency) à la version du package-lock
RUN npm ci && npx prisma generate

FROM deps AS migrate
CMD ["npx", "prisma", "migrate", "deploy"]

FROM node:20-alpine AS runtime
RUN apk add --no-cache openssl
WORKDIR /app

ENV NODE_ENV=production
ENV PORT=4000

COPY package.json package-lock.json ./
COPY prisma ./prisma/
RUN npm ci --omit=dev && npm cache clean --force
# Client Prisma généré dans l'étape deps
COPY --from=deps /app/node_modules/.prisma ./node_modules/.prisma
COPY src ./src/

EXPOSE 4000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:4000/health || exit 1

CMD ["node", "src/index.js"]
