# ============================================================
# HR Management System — Production Dockerfile
# Multi-stage build: Node.js (build) → nginx:alpine (serve)
# ============================================================

# ── Stage 1: Dependency installation ────────────────────────
FROM node:20-alpine AS deps
LABEL stage=deps

WORKDIR /app

# Copy package manifests first for layer-cache efficiency
COPY package.json package-lock.json* ./

# ci = clean, reproducible, audit-safe install
RUN npm ci --ignore-scripts


# ── Stage 2: Production build ────────────────────────────────
FROM node:20-alpine AS builder
LABEL stage=builder

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Build with production configuration (fileReplacements swap environment.ts)
RUN npm run build -- --configuration production


# ── Stage 3: Serve with hardened nginx ───────────────────────
FROM nginx:1.27-alpine AS production
LABEL maintainer="hr-system"
LABEL version="1.0.0"

# Remove default nginx config and default content
RUN rm -rf /etc/nginx/conf.d/default.conf /usr/share/nginx/html/*

# Copy compiled SPA assets
# Angular 17 (esbuild builder) outputs to dist/<project>/browser/
COPY --from=builder /app/dist/hr-management/browser /usr/share/nginx/html

# Copy hardened nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# nginx runs as non-root for security
RUN chown -R nginx:nginx /usr/share/nginx/html && \
    chown -R nginx:nginx /var/cache/nginx && \
    chown -R nginx:nginx /var/log/nginx && \
    touch /var/run/nginx.pid && \
    chown nginx:nginx /var/run/nginx.pid

USER nginx

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:8080/health || exit 1

CMD ["nginx", "-g", "daemon off;"]
