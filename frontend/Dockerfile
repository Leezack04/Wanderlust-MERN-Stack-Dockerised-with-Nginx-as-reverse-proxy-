FROM node:20-alpine
 
WORKDIR /app
 
# Copy package files first for layer caching
COPY package*.json ./
 
# Clean install of all frontend dependencies
# (react, vite, tailwindcss, axios, etc.)
RUN npm ci
 
# Copy all frontend source code
COPY . .
 
# Expose port 5173 — Vite's default dev server port
EXPOSE 5173
 
# Start Vite dev server, explicitly binding to 0.0.0.0
# This makes the server reachable from outside the container
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "5173"]
