---
name: gortex-ui-5-dirs
description: "Work in the ui +5 dirs area — 137 symbols across 8 files (75% cohesion)"
---

# ui +5 dirs

137 symbols | 8 files | 75% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:charm.land/bubbletea/v2`
- `internal/command/cli_progress.go`
- `internal/docker/namespace.go`
- `internal/ui/app.go`
- `internal/ui/dashboard.go`
- `internal/ui/logo.go`
- `internal/userstats/reader.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Hostname |
| `external-call::dep:charm.land/bubbletea/v2` | charm.land/bubbletea/v2 |
| `internal/command/cli_progress.go` | m, prefix, View |
| `internal/docker/namespace.go` | n, ctx, DockerRootDir, n, err, ... |
| `internal/ui/app.go` | navigateTo, sizeGuard, scrapeDoneMsg, scrapeTickMsg, View, ... |
| `internal/ui/dashboard.go` | hostname, selectedIndex, userStats, scraper, systemScraper, ... |
| `internal/ui/logo.go` | closure@67, l, closure@81, closure@131, l, ... |
| `internal/userstats/reader.go` | err, NewReader, namespace, c |

## Connected Communities

- **docker +11 dirs · github.com/stretchr/testify/req…** (8 cross-edges)
- **docker +11 dirs · Errorf** (4 cross-edges)
- **ui +1 dirs · Update · key** (3 cross-edges)
- **ui · Update · terminal_size_guard** (2 cross-edges)
- **ui · updateInstall** (2 cross-edges)
- **docker +4 dirs · Scrape** (2 cross-edges)
- **bubbles/v2 +1 dirs** (2 cross-edges)
- **ui +2 dirs · WithHelp** (2 cross-edges)
- **ui +4 dirs · len** (2 cross-edges)
- **gopsutil/v4 +2 dirs** (1 cross-edges)
- **ui +3 dirs · Format** (1 cross-edges)
- **ui +4 dirs · int** (1 cross-edges)
- **docker · NewEventWatcher** (1 cross-edges)
- **ui +7 dirs · string** (1 cross-edges)
- **ui +1 dirs · Update · cli_progress · app** (1 cross-edges)
- **ui +2 dirs · Focused** (1 cross-edges)
- **ui · Update · remove** (1 cross-edges)
- **. +1 dirs · Watch** (1 cross-edges)
- **metrics +2 dirs** (1 cross-edges)
- **. +1 dirs · ToLogFile** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-45")
explore(operation:"context", task:"understand ui +5 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
