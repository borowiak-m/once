---
name: gortex-docker-4-dirs-scrape
description: "Work in the docker +4 dirs · Scrape area — 149 symbols across 7 files (63% cohesion)"
---

# docker +4 dirs · Scrape

149 symbols | 7 files | 63% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `internal/background/runner_test.go`
- `internal/docker/scraper.go`
- `internal/docker/scraper_test.go`
- `internal/ui/install_activity.go`
- `internal/ui/starfield.go`
- `internal/userstats/scraper.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | make, WithCancel, delete |
| `internal/background/runner_test.go` | runner, TestRunnerShutdown, cancel, err, t, ... |
| `internal/docker/scraper.go` | stream, containerID, appData, ok, s, ... |
| `internal/docker/scraper_test.go` | samples, delivered, data, samples, s, ... |
| `internal/ui/install_activity.go` | cancel, ctx, NewInstallActivity, imageRef, hostname, ... |
| `internal/ui/starfield.go` | row, width, height, resize, i, ... |
| `internal/userstats/scraper.go` | namespace, NewScraper |

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (18 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (16 cross-edges)
- **docker +4 dirs · uint64** (9 cross-edges)
- **docker · Add** (5 cross-edges)
- **ui +2 dirs · View · . · scraper** (3 cross-edges)
- **docker +3 dirs · TestBackupDue** (2 cross-edges)
- **ui +7 dirs · string** (1 cross-edges)
- **ui +4 dirs · len** (1 cross-edges)
- **docker +1 dirs · containerAppName** (1 cross-edges)
- **. +1 dirs · Watch** (1 cross-edges)
- **ui +1 dirs · Update · cli_progress · app** (1 cross-edges)
- **. +2 dirs · run** (1 cross-edges)
- **docker +11 dirs · Errorf** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-35")
explore(operation:"context", task:"understand docker +4 dirs · Scrape", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
