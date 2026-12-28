FROM node:24-alpine AS build
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable
WORKDIR /app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages/client/package.json packages/client/
COPY packages/types/package.json packages/types/
RUN pnpm install --frozen-lockfile --filter spyfall-client...
COPY packages/client packages/client
COPY packages/types packages/types
# Leave empty to connect to the server through this image's /socket.io/ proxy (same origin).
# Set it to point the client at a separately hosted server instead.
ARG VITE_API_URL=""
ENV VITE_API_URL=$VITE_API_URL
RUN pnpm --filter spyfall-client run build

FROM nginx:stable-alpine-slim
# Where nginx proxies /socket.io/ to; "server" is the service name in the root compose.yaml
ENV SERVER_URL=http://server:8081
EXPOSE 80
COPY packages/client/nginx.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/packages/client/dist/ /usr/share/nginx/html
