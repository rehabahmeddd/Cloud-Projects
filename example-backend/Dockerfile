FROM golang:1.16-alpine

WORKDIR /app

COPY . .

RUN go build -o server

RUN adduser -D appuser

RUN chown -R appuser:appuser /app

USER appuser

ENV PORT=8080
ENV REQUEST_ORIGIN=https://example.com
ENV REDIS_HOST=localhost
ENV POSTGRES_HOST=localhost
ENV POSTGRES_USER=postgres
ENV POSTGRES_PASSWORD=postgres
ENV POSTGRES_DATABASE=postgres

EXPOSE 8080

CMD ["./server"]