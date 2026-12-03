# syntax=docker/dockerfile:1

##########
# Base stage — shared by all later stages
##########
FROM node:22-alpine AS base
WORKDIR /app

##########
# Dependencies stage — full dependency tree with reproducible install
##########
FROM base AS deps
COPY package.json package-lock.json ./
RUN npm ci

##########
# Dev stage — full deps + source, Vite dev server with hot reload
##########
FROM deps AS dev
ENV NODE_ENV=development
COPY . .
EXPOSE 5173
CMD ["npm", "run", "dev:test", "--", "--host", "0.0.0.0"]
# CMD ["sh", "-c", "npm test && npm run dev -- --host 0.0.0.0"]

##########
# Build stage — compiles TypeScript and bundles static assets to dist/
##########
FROM deps AS build
COPY . .
RUN npm run build

##########
# Production stage — static build served by nginx
##########
FROM nginx:1.27-alpine AS production
ENV NODE_ENV=production
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
