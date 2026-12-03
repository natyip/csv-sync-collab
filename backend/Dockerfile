# syntax=docker/dockerfile:1

##########
# Base stage — shared by all later stages
# Installs build tooling needed by better-sqlite3 (native module)
##########
FROM node:22-alpine AS base
WORKDIR /app
# python3, make, g++ are required to compile better-sqlite3 from source
RUN apk add --no-cache python3 make g++

##########
# Dependencies stage — full dependency tree (dev + prod) with reproducible install
##########
FROM base AS deps
COPY package.json package-lock.json ./
RUN npm ci

##########
# Dev stage — full deps + source, hot-reload via tsx watch
##########
FROM deps AS dev
ENV NODE_ENV=development
COPY . .
EXPOSE 5000
CMD ["npm", "run", "dev:test"]
# CMD ["sh", "-c", "npm test && npm run dev"]

##########
# Build stage — compiles TypeScript to dist/
##########
FROM deps AS build
COPY . .
# tsconfig has no "build" script; invoke tsc directly
RUN npx tsc

##########
# Production stage — slim runtime: prod deps only + compiled output
##########
FROM base AS production
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force
# Copy compiled JavaScript from the build stage (node_modules from deps is not carried over)
COPY --from=build /app/dist ./dist
EXPOSE 5000
# start_node runs plain node against dist/server.js
CMD ["node", "dist/server.js"]
