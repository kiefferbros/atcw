FROM node:alpine AS base
WORKDIR /home/node/app
RUN apk upgrade --no-cache
COPY "./package*.json"  ./
RUN npm install
COPY . .

FROM base as prod-build
ENV NODE_ENV=production
RUN npm run build

FROM node:alpine AS production
WORKDIR /home/node/app
ENV NODE_ENV=production
RUN apk upgrade --no-cache
COPY "./package*.json"  ./
RUN npm install
COPY --from=prod-build /home/node/app/dist/src ./dist/src
