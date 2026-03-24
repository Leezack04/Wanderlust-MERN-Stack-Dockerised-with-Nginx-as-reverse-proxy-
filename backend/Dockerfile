# Use Node.js 20 LTS on Alpine Linux
# Alpine is a minimal Linux (~5MB) — keeps the final image small
FROM node:20-alpine
 
# Set the working directory inside the container
# All subsequent commands run from /app
WORKDIR /app
 
# Copy ONLY package files first — before copying source code
# Docker caches this layer: if package.json hasn't changed,
# the next 'npm ci' step is skipped on rebuilds (much faster)
COPY package*.json ./
 
# Install dependencies using 'npm ci' (not npm install)
# npm ci = clean install, faster, uses package-lock.json exactly
# Ensures consistent dependency versions in every build
RUN npm ci
 
# Now copy the rest of the backend source code
# This is done AFTER npm ci so source code changes don't
# invalidate the npm install cache layer
COPY . .
 
# Tell Docker this container listens on port 5000
# This is documentation only — publishing happens in compose.yaml
EXPOSE 5000
 
# Command to run when the container starts
# Uses JSON array form (exec format) — more reliable than shell form
CMD ["npm", "start"]
