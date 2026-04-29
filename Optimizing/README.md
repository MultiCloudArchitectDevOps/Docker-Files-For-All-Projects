# 🐳 Node.js Docker Image Optimization (Dev vs Dev2)

This project demonstrates the difference between **optimized and unoptimized Docker images** for a Node.js application and explains how image size is affected by Dockerfile design.

---

# 📦 Docker Images

We built two images:

| Image | Type | Purpose |
|------|------|--------|
| `dev` | Optimized | Production-ready lightweight image |
| `dev2` | Unoptimized | Development / heavy image |

---

# ⚙️ Dockerfile Comparison

## ✅ Optimized Image (dev)

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --omit=dev




FROM node:18

WORKDIR /app

COPY . .

RUN npm install

EXPOSE 3000

CMD ["npm", "start"]

COPY . .

USER node

EXPOSE 3000

CMD ["npm", "start"]
