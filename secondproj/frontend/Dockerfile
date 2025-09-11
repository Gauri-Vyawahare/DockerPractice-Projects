# Stage 1: Build the application using Node.js
FROM node:18-alpine AS build

WORKDIR /app

# Copy package.json and package-lock.json first (better caching)
COPY package*.json ./

# Install dependencies cleanly
RUN npm install

# Copy the rest of the source code
COPY . .

# Build React app
RUN npm run build

# Stage 2: Use Nginx to serve the frontend content
FROM nginx:1.25.3-alpine

# Copy build files from the previous stage
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

