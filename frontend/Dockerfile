FROM node:24-alpine

# replace COPY with VOLUME?
# RUN mkdir /app
# VOLUME /app

WORKDIR /app

# what is this line?
COPY package*.json ./
RUN npm install

# why do it if volume is already mapped in compose.yaml?
COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
