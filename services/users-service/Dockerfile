# --- builder (for prod binary) ---
FROM golang:1.25.1 AS builder
WORKDIR /app
COPY go.mod go.sum* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o app ./cmd

# --- dev stage (Go 1.25.1 + Air + tar for skaffold sync) ---
FROM golang:1.25.1-alpine AS dev
WORKDIR /app
RUN apk add --no-cache bash ca-certificates tzdata curl tar git
RUN curl -sSfL https://raw.githubusercontent.com/cosmtrek/air/master/install.sh | bash -s -- -b /usr/local/bin
COPY . .
EXPOSE 8080
CMD ["air"]

# --- prod (distroless) ---
FROM gcr.io/distroless/static-debian12 AS prod
WORKDIR /
COPY --from=builder /app/app /app
EXPOSE 8080
CMD ["/app"]
