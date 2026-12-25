<p align="center">
  <img src="docs/assets/main_header.png" alt="Pastaay Logo">
  <br>
  <img src="docs/assets/main_description.png" alt="Pastaay Description">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v2.4.1-stable.svg" alt="Release">
  <img src="https://img.shields.io/badge/Go-1.26+-00ADD8?logo=go" alt="Go Version">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
</p>

**Pastaay** lets you test how a Go service handles slow calls, failed requests and missing data. Wrap the handler or driver you want to exercise, then change the policy while the service is running.

<p align="center">
  <a href="#quick-start"><img src=".github/readme/quick-start.svg" alt="Quick start" height="42"></a>
  <a href="docs/configuration.md"><img src=".github/readme/configuration.svg" alt="Configuration" height="42"></a>
  <a href="docs/pastaayctl.md"><img src=".github/readme/cli.svg" alt="CLI" height="42"></a>
  <a href="docs/operator.md"><img src=".github/readme/operator.svg" alt="Operator" height="42"></a>
  <a href="docs/web_console.md"><img src=".github/readme/web-console.svg" alt="Web console" height="42"></a>
</p>

## Quick start

Use Go 1.26 or later. In an existing Go module, pin the SDK to the v2.4.0 commit. The SDK code is unchanged in v2.4.1. The module still uses the original import path without a `/v2` suffix.

```sh
go get github.com/CemAkan/pastaay/pkg/ritual@191bf329d262
```

Save this policy as `pastaay.yaml`. It returns HTTP 429 only for requests to `/api/hello` that carry the test header.

```yaml
version: 1
policies:
  - name: rate-limit
    type: http
    target: /api/hello
    match_headers:
      X-Canary: "true"
    error_chance: 1
    error_code: 429
    error_body: '{"error":"rate limited"}'
```

Save the following as `main.go` in a new example directory alongside the policy.

```go
package main

import (
	"log"
	"net/http"

	"github.com/CemAkan/pastaay/pkg/config"
	"github.com/CemAkan/pastaay/pkg/ritual"
)

func main() {
	cfg, err := config.LoadConfig("pastaay.yaml")
	if err != nil {
		log.Fatal(err)
	}
	mgr := config.NewManager(cfg)
	stop, err := config.WatchConfig("pastaay.yaml", mgr.Update)
	if err != nil {
		log.Fatal(err)
	}
	defer stop()

	mux := http.NewServeMux()
	mux.HandleFunc("/api/hello", func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte("Hello, World!"))
	})
	handler := ritual.Middleware(mgr)(mux)
	log.Print(http.ListenAndServe("127.0.0.1:8080", handler))
}
```

Run `go run .` from that directory. In a second terminal, compare the responses.

```sh
curl -i http://127.0.0.1:8080/api/hello
curl -i -H 'X-Canary: true' http://127.0.0.1:8080/api/hello
```

The first request reaches the handler and returns 200. The second returns 429 before the handler runs. Set `error_chance` to `0`, save the file and repeat the second request after the watcher reloads it. Both requests should now return 200.

<p align="center">
  <img src="docs/assets/hot_reload_demo.gif" width="850" alt="Reloading a policy while the service runs">
</p>

## Where faults take effect

| Integration | Behavior |
| --- | --- |
| HTTP | Match paths and headers, delay entry or return an error before the handler runs. |
| gRPC | Evaluate each message or reuse a decision across a stream. |
| SQL | Delay or reject a statement. Commit and rollback pass through to the driver. |
| Redis | Simulate a miss for a selected GET, HGET or ZSCORE. A matching error in a mixed pipeline stops the whole batch before dispatch. |
| MongoDB | The command monitor can delay and record events. Use `WrapClient` to reject `RunCommand` before dispatch. |
| Kafka and RabbitMQ | Match message metadata and test consumer behavior under delays, errors or dropped deliveries. |
| Host resources | Apply CPU or memory pressure in an isolated test process. |

A client timeout alone cannot tell you whether an operation ran. For retry tests, check the stored value or count handler calls as well as recording the client error.

## Managing experiments

The manager indexes rules by protocol. Each interceptor checks the relevant rules against the request. The amount of work depends on the rules and inputs. See [engine internals](docs/architecture.md) for snapshot handling, matching and tracing.

- [Configuration](docs/configuration.md) covers YAML fields, limits and per-protocol examples.
- [pastaayctl](docs/pastaayctl.md) validates files, previews policies and controls a running engine.
- [Remote control](docs/remote_control.md) covers webhooks, Redis Pub/Sub and ConfigMap polling.
- [Kubernetes operator](docs/operator.md) reconciles `ChaosPolicy` resources for one engine namespace.
- [GitOps examples](examples/gitops/README.md) show declarative policy management.

### Upgrading the operator

Check `PASTAAY_ENGINE_NAMESPACE` before upgrading. It defaults to `default` even if you supply a custom webhook URL. See the [v2.4.0 upgrade notes](docs/releases/v2.4.0.md#operator-upgrade) for pending deletions and rollback.

## Web console

The [integration demo](examples/demo) registers the [web console](docs/web_console.md) at `http://localhost:2112/console`. Inspect active policies, watch fault counts and build a new policy. The minimal HTTP example above only serves `/api/hello`.

<p align="center">
  <img src="docs/assets/web_console_demo.gif" width="850" alt="Pastaay web console and telemetry panels">
</p>

## Running the demos

From the repository root, prepare the dependencies for the demo Dockerfile. Use an isolated local environment. The Compose file publishes service ports and enables development access without a webhook token.

```sh
go mod vendor
docker compose -f examples/demo/docker-compose.yml up -d --build
docker compose -f examples/demo/docker-compose.yml logs -f app
```

The API listens on port 8080. Metrics are available at `http://localhost:2112/metrics`. Stop the demo with `docker compose -f examples/demo/docker-compose.yml down`.

For the standalone terminal visualizer, run the following from the repository root.

```sh
cd examples/visualizer
go run .
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow and test guidelines. Pastaay is distributed under the [MIT License](LICENSE).

## Project background

[I Built a Chaos Engine That Goes Where No Tool Has Gone Before](https://medium.com/@cemakan/i-built-a-chaos-engineering-engine-that-goes-where-no-tool-has-gone-before-65d88fb141f3)

<p align="center">
  <img src="docs/assets/main_footer.png" alt="Pastaay QR Code">
</p>


