FROM node:20-bullseye

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY app/ .

RUN npm run build
CMD ["npm", "start"]
