# Stage 1 — install dependencies and build the Vite app
FROM dhi.io/node:24-alpine3.23-dev AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps
COPY . .
RUN npm run build

# Stage 2 — minimal runtime for Vite preview
FROM dhi.io/node:24-alpine3.23
WORKDIR /app
COPY --from=build --chown=65532:65532 /app/node_modules ./node_modules
COPY --from=build --chown=65532:65532 /app/dist ./dist
COPY --chown=65532:65532 vite.preview.config.js ./vite.config.js
ENV NODE_ENV=production
EXPOSE 4173
USER 65532:65532
CMD ["node", "./node_modules/vite/bin/vite.js", "preview", "--host", "0.0.0.0", "--port", "4173"]
