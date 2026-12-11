# silent-meadow

![CI](https://img.shields.io/github/actions/workflow/status/sledigabelsm/silent-meadow/ci.yml?branch=main&label=CI) ![Go](https://img.shields.io/badge/go-1.21+-00ADD8) ![GoDoc](https://img.shields.io/badge/godoc-reference-00ADD8) ![License](https://img.shields.io/github/license/sledigabelsm/silent-meadow?color=blue)

silent-meadow is a Go HTTP service featuring gorilla/mux routing, an in-memory item store with sync.RWMutex, request logging and panic recovery middleware chains, and graceful shutdown on SIGINT/SIGTERM. The server exposes /api/health and /api/items endpoints. Includes Dockerfile and CI workflow.

## Features

- GitHub Actions CI with go test and go build
- HTTP server with gorilla/mux routing and standard net/http handlers
- Request logging middleware with method, path, and duration
- /api/health endpoint returning JSON status and timestamp
- Single binary deployment -- no external runtime dependencies
- Multi-stage Dockerfile: golang:1.21-alpine builder, alpine:3.19 final
- Panic recovery middleware with stack trace printing

## Prerequisites

- Go 1.21 or higher
- Docker (optional, for containerized deployment)

## Installation

```bash
go get https://github.com/sledigabelsm/silent-meadow
# or build from source
git clone https://github.com/sledigabelsm/silent-meadow.git
cd silent-meadow && go build -o bin/server cmd/server/main.go
# or run with Docker
docker build -t silent-meadow . && docker run -p 8080:8080 silent-meadow
```

## Usage

```bash
# Run the server (defaults to :8080)
go run cmd/server/main.go
# => Server starting on :8080

# Build a production binary
go build -o bin/server cmd/server/main.go

# Run with a custom port
PORT=3000 ./bin/server

# Health check
curl http://localhost:8080/api/health
# => {"status":"ok","timestamp":"2024-01-15T10:30:00Z"}

# Run tests
go test ./... -v

# Build with Docker
docker build -t silent-meadow .
docker run -p 8080:8080 silent-meadow
```

## Project Structure

```
silent-meadow/
├── cmd/server/main.go
├── internal/
│   ├── handler/handler.go
│   └── middleware/middleware.go
├── go.mod  go.sum  Dockerfile  Makefile  .env.example
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
go test ./... -v
# with coverage
go test ./... -cover -coverprofile=coverage.out
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the Apache-2.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 maya smith.
