FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
RUN mkdir -p data
# run as a normal user, not root
RUN chown -R node:node /app
USER node
ENV PORT=3847
EXPOSE 3847
CMD ["npm", "start"]
