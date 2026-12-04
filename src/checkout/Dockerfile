FROM node:24-slim AS builder

WORKDIR /app

RUN corepack enable
COPY package.json yarn.lock .yarnrc.yml ./
COPY .yarn ./.yarn
RUN yarn install --immutable
COPY . .

RUN yarn build && yarn workspaces focus --production

FROM node:24-slim

WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder --chown=1000:1000 /app/package.json /app/
COPY --from=builder --chown=1000:1000 /app/node_modules /app/node_modules
COPY --from=builder --chown=1000:1000 /app/dist /app/dist
USER 1000

EXPOSE 8080

CMD ["node","dist/main"]# trigger ci image tag sync
