# Frontend Dockerfile - Simple Nginx setup
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build the frontend
RUN npm run build

# Production stage with Nginx
FROM nginx:1.27-alpine

# Update Alpine packages and install dependencies
RUN apk update && apk upgrade && apk add --no-cache netcat-openbsd gettext && \
    rm -rf /var/cache/apk/*

# Copy built assets
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy custom nginx config (force fresh copy)
COPY nginx.conf /etc/nginx/conf.d/default.conf
RUN echo "nginx.conf updated at $(date)" > /tmp/nginx-build-time

# gettext is already installed in the upgrade step above

# Create startup script for environment variable substitution
RUN echo '#!/bin/sh' > /start.sh && \
    echo 'envsubst < /usr/share/nginx/html/index.html > /tmp/index.html' >> /start.sh && \
    echo 'mv /tmp/index.html /usr/share/nginx/html/index.html' >> /start.sh && \
    echo 'nginx -g "daemon off;"' >> /start.sh && \
    chmod +x /start.sh

# Fix nginx permissions (run as root for nginx)
RUN chmod -R 755 /usr/share/nginx/html

# Create nginx directories with proper permissions
RUN mkdir -p /var/cache/nginx/client_temp && \
    mkdir -p /var/log/nginx && \
    chmod -R 755 /var/cache/nginx && \
    chmod -R 755 /var/log/nginx

# Expose port
EXPOSE 80

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost/ || exit 1

# Start nginx with environment variable substitution
CMD ["/start.sh"]