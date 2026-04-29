FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --omit=dev

COPY . .

USER node

EXPOSE 3000

CMD ["npm", "start"]


##############################################

FROM node:18-alpine

# Use non-root user already present in image
WORKDIR /app

# Copy only dependency files first (important for caching)
COPY package*.json ./

# Install only production dependencies
RUN npm install --omit=dev && npm cache clean --force

# Copy application source (filtered via .dockerignore)
COPY . .

# Use non-root user
USER node

EXPOSE 3000

CMD ["node", "server.js"]
