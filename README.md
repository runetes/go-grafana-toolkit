# go-grafana-toolkit

Two Go modules for teams that run several Grafana Cloud stacks. [`publisher`](publisher/README.md) syncs folders of dashboard JSON from your repository to those stacks. [`client`](client/README.md) wraps the official Grafana Cloud and Grafana HTTP API clients. Neither ships a command: you call them from your own program, typically in CI.

Maturity: Experimental ([what that means](https://runetes.dev/#maturity)).

> **Warning:** a preview run can delete your real dashboards. `.deleted` files ignore `idSuffix`. See [Known limitations](#known-limitations).

## Install

`client` needs Go 1.22 or later, `publisher` Go 1.23.4. Both need a Grafana Cloud token, in `GRAFANA_CLOUD_TOKEN`, that can list stacks and manage stack service accounts.

```sh
go get github.com/runetes/go-grafana-toolkit/publisher@latest
go get github.com/runetes/go-grafana-toolkit/client@latest
```

There is no tagged release, so these record pseudo-versions of `main`.

## Publish dashboards

```go
package main

import (
	"flag"
	"log"
	"os"

	"github.com/runetes/go-grafana-toolkit/publisher"
)

func main() {
	all := flag.Bool("all", false, "publish to every stack, not only testStack")
	flag.Parse()

	// Publish returns nil without a token, so fail here.
	if _, ok := os.LookupEnv("GRAFANA_CLOUD_TOKEN"); !ok {
		log.Fatal("GRAFANA_CLOUD_TOKEN is not set")
	}
	p, err := publisher.NewPublisher(publisher.WithConfigPath("publisher-config.yaml"))
	if err != nil {
		log.Fatal(err)
	}
	if err := p.Publish(*all); err != nil {
		log.Fatal(err)
	}
}
```

`publisher-config.yaml` (all fields are described in the [publisher README](publisher/README.md)):

```yaml
commonDashboards:          # every stack
  localFolder: dashboards/common
  grafanaFolder: Platform
customDashboards:          # customStack only
  localFolder: dashboards/central
  grafanaFolder: Fleet
customStack: central
testStack: sandbox         # the only stack touched without -all
exclusions: [legacy]
```

Each `*.json` file wraps the dashboard in a `dashboard` key, as `GET /api/dashboards/uid/<uid>` returns it. Uploads overwrite what is in Grafana. Datasource variables named `PROMPRO`, `LOGSPRO` and `LOGUSAGE`, and a custom variable `STACKID`, are pointed at the target stack. To remove a dashboard, rename its file to end in `.deleted`; it must contain the `uid`.

## Use the client

```go
package main

import (
	"fmt"
	"log"

	grafana "github.com/runetes/go-grafana-toolkit/client"
)

func main() {
	cloud, err := grafana.NewCloudClient() // reads GRAFANA_CLOUD_TOKEN
	if err != nil {
		log.Fatal(err)
	}
	stack, err := cloud.GetStack("mystack")
	if err != nil {
		log.Fatal(err)
	}
	sc, err := cloud.NewStackClient(stack) // creates a temporary Editor account
	if err != nil {
		log.Fatal(err)
	}
	defer func() {
		if err := sc.Cleanup(); err != nil { // deletes it
			log.Print(err)
		}
	}()
	folder, err := sc.EnsureFolder(nil, "Team")
	if err != nil {
		log.Print(err)
		return
	}
	fmt.Println(stack.StackURL, folder.UID)
}
```

## Main functions

| Function | What it does |
| --- | --- |
| `publisher.NewPublisher` | Load the configuration. Options: `WithConfigPath`, `WithConfig`, `WithCloudClient`. |
| `Publisher.Publish(all)` | `false`: everything to `testStack`. `true`: common to every stack, custom to `customStack`. |
| `publisher.IsConfigured`, `LoadPublisherConfig` | Check for and read the configuration file. |
| `client.NewCloudClient` | `GetStack`, `ListStacks`, service accounts, tokens, `NewStackClient`. |
| Stack client | `UploadDashboard`, `GetDashboard`, `DeleteDashboard`, `EnsureFolder`, `GetDataSource`, `ListDashboardIDsInFolder`, `Cleanup`. |

## Known limitations

- **A `.deleted` file deletes the dashboard with its raw `uid`, even when `idSuffix` is set.** A preview run therefore deletes the real dashboard, not the suffixed copy.
- **`idSuffix` is ignored unless `rootFolder` is set.** Without it, a preview overwrites the real dashboards.
- `Publish` returns `nil` when `GRAFANA_CLOUD_TOKEN` is unset.
- The temporary token expires after 500 seconds. If creating it fails, the service account is left behind.
- Failed stacks are retried for up to 15 minutes, also for errors that cannot heal, such as invalid JSON.
- Any file in a dashboard folder not ending in `.json` or `.deleted` fails the sync. Subfolder dashboards land in the same Grafana folder.
- A `templating` block without a `list` makes the publisher panic.
- A wrong `testStack` or `customStack` slug is not reported as such: the run fails on an empty stack. With `rootFolder` and `-all`, set `customStack`.
- Service accounts are named by the minute, so two runs against one stack can collide.
- Folder and dashboard listings are not paginated. `GetDashboard` leaves `Title` and `FolderUID` empty.

## Documentation

- <https://go-grafana-toolkit.runetes.dev/> (source: [`site/index.html`](site/index.html))
- pkg.go.dev: [publisher](https://pkg.go.dev/github.com/runetes/go-grafana-toolkit/publisher), [client](https://pkg.go.dev/github.com/runetes/go-grafana-toolkit/client)

## Develop

Each module has its own `go.mod`. The tests use fakes and need no Grafana account.

```sh
go -C client test ./...
go -C publisher test ./...
```

`publisher` builds against the published `client`, not your local copy. To change both, run `go work init ./client ./publisher`. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

MIT, see [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md). A community fork of [adevinta/go-grafana-toolkit](https://github.com/adevinta/go-grafana-toolkit), maintained by Runetes.
