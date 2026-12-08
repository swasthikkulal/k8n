# Use lightweight official Node.js runtime
FROM node:20-alpine

# Set working directory inside container
WORKDIR /app

# Copy dependency manifests first for efficient caching
COPY package*.json ./

# Install production dependencies
RUN npm install --omit=dev

# Copy the rest of the application files
COPY . .

# Expose port 80 (matches server.js default port)
EXPOSE 80

# Set environment variable
ENV PORT=80

# Start the Express server
CMD ["node", "server.js"]