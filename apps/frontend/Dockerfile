FROM node:16-alpine AS builder

WORKDIR /app

RUN npm install -g pnpm@7.26.3

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages ./packages
COPY apps/frontend ./apps/frontend

RUN pnpm install --frozen-lockfile

ARG NEXT_PUBLIC_AUTH0_CLIENT_ID
ARG NEXT_PUBLIC_AUTH0_DOMAIN
ARG NEXT_PUBLIC_AUTH0_AUDIENCE
ARG NEXT_PUBLIC_GRAPHQL_END_POINT

ENV NEXT_PUBLIC_AUTH0_CLIENT_ID=${NEXT_PUBLIC_AUTH0_CLIENT_ID}
ENV NEXT_PUBLIC_AUTH0_DOMAIN=${NEXT_PUBLIC_AUTH0_DOMAIN}
ENV NEXT_PUBLIC_AUTH0_AUDIENCE=${NEXT_PUBLIC_AUTH0_AUDIENCE}
ENV NEXT_PUBLIC_GRAPHQL_END_POINT=${NEXT_PUBLIC_GRAPHQL_END_POINT}

RUN pnpm run build --filter=frontend

FROM node:16-alpine AS runner

WORKDIR /app

RUN npm install -g pnpm@7.26.3

COPY --from=builder /app/package.json ./
COPY --from=builder /app/pnpm-lock.yaml ./
COPY --from=builder /app/pnpm-workspace.yaml ./
COPY --from=builder /app/packages ./packages
COPY --from=builder /app/apps/frontend ./apps/frontend

RUN pnpm install --frozen-lockfile --prod

WORKDIR /app/apps/frontend

EXPOSE 3000

CMD ["pnpm", "start"]
