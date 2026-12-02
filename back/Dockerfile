FROM node:26-alpine
WORKDIR /code
COPY . .
RUN npm install
RUN npx prisma migrate dev
RUN npx prisma generate
EXPOSE 3000
CMD ["npm","run","start"]