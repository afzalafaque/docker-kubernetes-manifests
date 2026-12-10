# Multi-stage build: compile Angular assets with Node, serve static files with Nginx.
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build -- --configuration production

FROM nginx:alpine
EXPOSE 80
# Change this path to match the outputPath in your angular.json.
ARG ANGULAR_DIST_DIR=dist/angular_docker_app/browser
COPY --from=build /app/${ANGULAR_DIST_DIR}/ /usr/share/nginx/html/
