# ── Stage 1: Build the frontend ──────────────────────────────────────
FROM oven/bun:1.2.22-alpine AS builder
WORKDIR /app

# Install dependencies (frozen for reproducibility)
COPY package.json bun.lock* ./
RUN bun install --frozen-lockfile

# Copy source and build
COPY . .
RUN bun run build

# ── Stage 2: Serve via Nginx ─────────────────────────────────────────
FROM nginx:1.27-alpine

# Copy built assets and custom config
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:80/ || exit 1

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
