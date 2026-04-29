# 🐳 Node.js Docker Image Optimization Project

This project demonstrates the difference between an **unoptimized Docker image** and an **optimized production-ready Docker image** using Node.js.

It explains how Dockerfile structure, dependency handling, and base image selection affect **image size, performance, and security**.

---

# 📦 Docker Image Comparison

| Version | Type | Purpose |
|--------|------|--------|
| ❌ Unoptimized | `node:18` | Simple development setup |
| ✅ Optimized | `node:18-alpine` | Production-ready lightweight setup |

---

# ❌ 1. Unoptimized Dockerfile (Large Image)

```dockerfile
FROM node:18

WORKDIR /app

COPY . .

RUN npm install

EXPOSE 3000

CMD ["npm", "start"]

---

#optimized Dockerfile (Large Image)

# optimized Dockerfile (small Image)
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY . .

USER node

EXPOSE 3000

CMD ["npm", "start"]
