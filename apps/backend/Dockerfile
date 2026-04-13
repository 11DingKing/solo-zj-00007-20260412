FROM node:16-alpine AS builder

WORKDIR /app

RUN npm install -g pnpm@7.26.3

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages ./packages
COPY apps/backend ./apps/backend

RUN pnpm install --frozen-lockfile

RUN pnpm run build --filter=backend

FROM node:16-alpine AS runner

WORKDIR /app

RUN npm install -g pnpm@7.26.3

COPY --from=builder /app/package.json ./
COPY --from=builder /app/pnpm-lock.yaml ./
COPY --from=builder /app/pnpm-workspace.yaml ./
COPY --from=builder /app/packages ./packages
COPY --from=builder /app/apps/backend ./apps/backend

RUN pnpm install --frozen-lockfile --prod

WORKDIR /app/apps/backend

EXPOSE 5001

CMD ["node", "dist/index.js"]
