FROM node:20-alpine
 
WORKDIR /app
 
# Copy package.json & lock file first
COPY package*.json ./
 
# Install ALL dependencies (dev bhi chahiye ts-node/nodemon ke liye)
RUN npm install --legacy-peer-deps
 
COPY . .
 
EXPOSE 3000

CMD ["npm", "run", "dev"]