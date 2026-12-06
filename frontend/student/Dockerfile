# Stage 0, "build-stage", based on Node.js, to build and compile the frontend
FROM node:24.22.2-alpine AS build-stage

WORKDIR /app

COPY package*.json /app/

RUN npm ci

COPY ./ /app/

ARG VITE_API_URL=${VITE_API_URL}
# Defaults off; pass true via compose build args to enable notes UI at build time.
ARG VITE_NOTES_FEATURE_ENABLED=false
ENV VITE_NOTES_FEATURE_ENABLED=$VITE_NOTES_FEATURE_ENABLED

RUN npm run build


# Stage 1, based on Nginx, to have only the compiled app, ready for production with Nginx
FROM nginx:1.31.10-alpine

COPY --from=build-stage /app/dist/ /usr/share/nginx/html

COPY ./nginx.conf /etc/nginx/conf.d/default.conf
COPY ./nginx-backend-not-found.conf /etc/nginx/extra-conf.d/backend-not-found.conf
