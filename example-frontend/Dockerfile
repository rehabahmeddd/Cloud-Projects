FROM node:16

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

ARG REACT_APP_BACKEND_URL

ENV REACT_APP_BACKEND_URL=$REACT_APP_BACKEND_URL

RUN npm run build

RUN npm install -g serve

RUN useradd -m appuser

RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]