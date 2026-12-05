# Dockerfile Best Practices

> _2026-12-05_ | Category: **devops**

Write efficient, secure Docker images.

```dockerfile
# 1. Use specific base image tags (not :latest)
FROM node:20-alpine AS builder

# 2. Set working directory
WORKDIR /app

# 3. Copy dependency files FIRST (cache layers)
COPY package*.json ./
RUN npm ci --only=production

# 4. Copy source code AFTER dependencies
COPY . .
RUN npm run build

# 5. Multi-stage: production image
FROM node:20-alpine
WORKDIR /app
RUN addgroup -S app && adduser -S app -G app  # non-root user
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER app
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### Rules
1. Use `.dockerignore` (exclude node_modules, .git)
2. One process per container
3. Use `COPY` over `ADD`
4. Don't run as root
5. Pin dependency versions
6. Minimize layers (combine RUN commands)

**Key Takeaway**: Layer ordering matters for cache. Dependencies change less often than code — copy them first.
