# Base image
FROM node:20-alpine

# Create non-root user
RUN addgroup app && adduser -S -G app app

# Create app directory and assign ownership
RUN mkdir -p /app && chown -R app:app /app

# Set working directory
WORKDIR /app

# Copy package files
COPY --chown=app:app package*.json ./

# Switch to non-root user
USER app

# Install dependencies
RUN npm install

# Copy remaining files
COPY --chown=app:app . .

# Expose Vite port
EXPOSE 5173

# Start app
CMD ["npm", "run", "dev"]