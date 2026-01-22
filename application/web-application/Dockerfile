#Version_2
# ---------- Build stage ----------
# FROM node:12-alpine AS build

# WORKDIR /usr/src/app

# COPY package*.json ./
# RUN npm install

# COPY . .
# RUN npm run build --prod

# # ---------- Runtime stage ----------
# FROM nginx:alpine

# COPY --from=build /usr/src/app/dist /usr/share/nginx/html

# EXPOSE 80

# CMD ["nginx", "-g", "daemon off;"]

#version_1
FROM node:12-alpine

# Create directory

WORKDIR /usr/src/app

# Copy only package files first (layer cache)

COPY package*.json ./

# Install dependencies

RUN npm install

# Copy the rest of the application

COPY . .

# Expose Angular port

EXPOSE 4200

# Start dev server  
CMD ["npm", "start"]

# 
#CMD ["npm", "start", "--", "--host", "0.0.0.0"]