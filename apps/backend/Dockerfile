# ── Stage 1: Install dependencies ────────────────────────────────────
FROM oven/bun:1.2.22-alpine AS deps
WORKDIR /app

# Copy only lockfiles and package manifests for cache-efficient installs
COPY package.json bun.lock* ./
COPY packages/database/package.json ./packages/database/
COPY apps/backend/package.json ./apps/backend/

RUN bun install --frozen-lockfile

# ── Stage 2: Build / Generate ────────────────────────────────────────
FROM deps AS builder

# Copy shared database package (schema + drizzle config)
COPY packages/database ./packages/database

# Generate Drizzle client artifacts
WORKDIR /app/packages/database
RUN bunx drizzle-kit generate 2>/dev/null || true

# ── Stage 3: Production runtime ──────────────────────────────────────
FROM oven/bun:1.2.22-alpine AS runtime
WORKDIR /app

# Security: run as non-root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/packages/database/node_modules ./packages/database/node_modules
COPY --from=builder /app/apps/backend/node_modules ./apps/backend/node_modules

COPY packages/database ./packages/database
COPY apps/backend ./apps/backend

WORKDIR /app/apps/backend

# Health check: calls the /health endpoint
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1

USER appuser

EXPOSE 3000

CMD ["bun", "run", "src/server.ts"]