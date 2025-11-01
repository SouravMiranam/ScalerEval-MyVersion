FROM node:14

WORKDIR /app

COPY package*.json ./

RUN git config --global url.https://github.com/.insteadOf git://github.com/
RUN npm install --legacy-peer-deps

COPY . .

EXPOSE 10000

# ✅ Run Vue CLI directly instead of npm run (avoids duplicate --port flags)
CMD ["npx", "vue-cli-service", "serve", "--port", "10000", "--host", "0.0.0.0", "--disable-host-check"]

