FROM node:20-alpine AS builder
WORKDIR /repo
RUN corepack enable
COPY . .
RUN pnpm install --frozen-lockfile
RUN pnpm --filter web build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001

# Copy the entire standalone tree to /app — preserves the monorepo
# directory structure that the standalone server expects.
COPY --from=builder --chown=nodejs:nodejs /repo/apps/web/.next/standalone ./
COPY --from=builder --chown=nodejs:nodejs /repo/apps/web/.next/static ./apps/web/.next/static
COPY --from=builder --chown=nodejs:nodejs /repo/apps/web/public ./apps/web/public

USER nodejs
EXPOSE 8080
CMD ["sh", "-c", "PORT=${PORT:-8080} node apps/web/server.js"]
