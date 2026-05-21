FROM node:20-alpine
WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm install

# Copy source code
COPY . .

# Build TypeScript ke JavaScript
RUN npm run build

# Expose port
EXPOSE 3000

# Jalankan aplikasi
CMD ["node", "dist/index.js"]