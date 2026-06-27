# 🛠️ otelkit

> 🔭 A developer-friendly observability toolkit for [OpenTelemetry](https://opentelemetry.io/) — a local OTLP receiver, an interactive terminal dashboard, and a one-call Go SDK, all in a single binary.

[![Go](https://img.shields.io/badge/Go-1.25-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-OTLP-425CC7?logo=opentelemetry&logoColor=white)](https://opentelemetry.io/)

---

## ✨ Overview

**otelkit** runs alongside your application as a local **OTLP/gRPC receiver** (default port `:4317`). It collects traces, metrics, and logs, stores them locally in **SQLite**, and renders them in a real-time **TUI dashboard** — so you can debug instrumentation on your laptop without spinning up a full Jaeger/Grafana stack.

When you're ready for real backends, otelkit can **fan out** the same signals to Jaeger, Prometheus, Loki, SigNoz, or any generic OTLP endpoint — no code changes required.

## 🚀 Features

- 📡 **OTLP/gRPC receiver** — standards-compliant ingest for traces, metrics, and logs
- 🖥️ **Interactive TUI dashboard** — browse spans, waterfalls, logs, and metrics live in your terminal
- 💾 **Local SQLite storage** — query and replay telemetry across runs (or run in-memory)
- 🔀 **Multi-backend fanout** — forward to Jaeger, Prometheus, Loki, SigNoz, or generic OTLP (with TLS & auth headers)
- 🧰 **One-call Go SDK** — `sdk.Bootstrap(...)` wires up trace/metric/log providers in a single line
- 🌐 **Auto-instrumentation** — HTTP middleware, instrumented `database/sql` wrapper, and `slog` bridge
- ⚙️ **YAML config + profiles** — `dev`, `signoz`, and `prod` profiles with env-var expansion

## 📦 Installation

```bash
# Install the CLI
go install github.com/rahulSailesh-shah/otelkit/cmd/otelkit@latest

# …or build from source
git clone https://github.com/rahulSailesh-shah/otelkit.git
cd otelkit
make build      # produces ./bin/otelkit
```

## ⚡ Quick Start

Launch your app with the OTLP receiver and live dashboard attached:

```bash
otelkit run --service my-app -- go run ./cmd/server
```

Point your service's OTLP exporter at `localhost:4317`, and the telemetry will stream straight into otelkit.

## 🖥️ CLI Usage

```bash
otelkit run [flags] -- <command> [args...]
```

| 🚩 Flag | Description |
| --- | --- |
| `--service` | Injects `OTEL_SERVICE_NAME` into the child process |
| `--config` | Path to `otelkit.yaml` (auto-discovered by default) |
| `--profile` | Activate a config profile (`dev` / `signoz` / `prod`) |
| `--child-log` | Path for the child's stdout/stderr when the TUI is active |
| `--db` | Path to the SQLite database (default `otelkit.db`) |

Other commands:

- 📊 `otelkit dash` — open the TUI against an existing database
- 🏷️ `otelkit version` — print the build version

## 🧰 Using the SDK

Instrument a Go service with a single bootstrap call:

```go
package main

import (
	"context"
	"log/slog"
	"net/http"
	"os"

	"github.com/rahulSailesh-shah/otelkit/pkg/otelkitdb"
	"github.com/rahulSailesh-shah/otelkit/pkg/otelkitlog"
	"github.com/rahulSailesh-shah/otelkit/pkg/otelkitmw"
	"github.com/rahulSailesh-shah/otelkit/pkg/sdk"
)

func main() {
	// 🔌 Wire up trace / metric / log providers in one call.
	shutdown, err := sdk.Bootstrap(
		sdk.WithServiceName("demo-api"),
		sdk.WithServiceVersion("0.1.0"),
		sdk.WithEndpoint("localhost:4317"),
	)
	if err != nil {
		slog.Error("init failed", "error", err)
		os.Exit(1)
	}
	defer shutdown(context.Background())

	// 📝 Bridge slog → OpenTelemetry logs.
	slog.SetDefault(slog.New(otelkitlog.Wrap(slog.NewTextHandler(os.Stdout, nil))))

	// 🗄️ Instrumented database/sql connection.
	db, _ := otelkitdb.Open("sqlite3", "./demo.db")
	defer db.Close()

	// 🌐 Auto-traced HTTP handler.
	mux := http.NewServeMux()
	http.ListenAndServe(":8081", otelkitmw.NewHandler(mux, "demo-api"))
}
```

A full working example lives in [`examples/demo`](examples/demo).

## ⚙️ Configuration

otelkit is configured via `otelkit.yaml` (auto-discovered, or set with `--config` / `OTELKIT_CONFIG`):

```yaml
receiver:
  grpc_addr: ":4317"      # OTLP gRPC endpoint your service dials

storage:
  enabled: true            # false → in-memory, nothing persisted
  path: ${OTELKIT_DB_PATH:-./otelkit.db}

tui:
  enabled: false
  refresh: 2s

fanout: []                 # forward signals to external backends (see profiles)
```

Common environment overrides:

| 🌱 Variable | Overrides |
| --- | --- |
| `OTELKIT_CONFIG` | Path to the config file |
| `OTELKIT_PROFILE` | Active profile (`dev` / `signoz` / `prod`) |
| `OTELKIT_GRPC_ADDR` | `receiver.grpc_addr` |
| `OTELKIT_STORAGE_ENABLED` | `storage.enabled` |
| `OTELKIT_STORAGE_PATH` | `storage.path` |
| `OTELKIT_TUI_ENABLED` | `tui.enabled` |

### 🔀 Fanout targets

| Type | Signals | Required field |
| --- | --- | --- |
| 🟣 `jaeger` | traces | `endpoint` (OTLP gRPC addr) |
| 🟠 `prometheus` | metrics | `listen` (scrape addr) |
| 🔵 `loki` | logs | `endpoint` (push URL) |
| 🟢 `signoz` | traces + metrics + logs | `endpoint` (OTLP gRPC addr) |
| ⚪ `otlp` | traces + metrics + logs | `endpoint` (OTLP gRPC addr) |

## 🐳 Local Backend Stacks

Spin up a full backend stack with the bundled Docker Compose files:

```bash
# Grafana stack: Jaeger + Prometheus + Loki + Grafana
make grafana-up          # UIs: Jaeger :16686 · Prometheus :9090 · Grafana :3000
make run-grafana         # run the demo wired to the Grafana stack
make grafana-down

# SigNoz stack: ZooKeeper + ClickHouse + OTel Collector + SigNoz UI
make signoz-up           # UI: http://localhost:8080
make run-signoz          # run the demo wired to SigNoz
make signoz-down
```

## 🧪 Development

```bash
make build      # build the CLI to ./bin/otelkit
make test       # run the test suite (incl. examples/demo)
make tidy       # go mod tidy + go work sync
make demo       # run the demo app directly
make sqlc-gen   # regenerate sqlc database code
```

## 📁 Project Layout

```
cmd/otelkit/      # CLI entrypoint
pkg/sdk/          # one-call OTel bootstrap
pkg/otelkitmw/    # HTTP middleware
pkg/otelkitdb/    # instrumented database/sql wrapper
pkg/otelkitlog/   # slog → OTel log bridge
internal/cli/     # run / dash / version commands
internal/tui/     # Bubble Tea terminal dashboard
internal/export/  # fanout exporters (jaeger, prometheus, loki, signoz, otlp)
internal/store/   # SQLite storage + migrations
examples/demo/    # end-to-end example service
infra/            # docker-compose stacks (Grafana, SigNoz)
```

## 📄 License

No license file is currently present in the repository. Please check with the maintainer before reuse.
