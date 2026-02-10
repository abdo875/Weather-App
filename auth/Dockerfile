
FROM golang:1.22-alpine AS builder
WORKDIR /app

COPY  src/main/go.mod src/main/go.sum ./

COPY src/authdb ./authdb

RUN go mod download

COPY src/main .

RUN go build -o app

FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/app .
EXPOSE 8080
CMD ["./app"]

