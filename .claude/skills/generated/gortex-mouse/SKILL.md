---
name: gortex-mouse
description: "Work in the mouse area — 113 symbols across 2 files (75% cohesion)"
---

# mouse

113 symbols | 2 files | 75% cohesion

## When to Use

Use this skill when working on files in:
- `internal/mouse/tracker.go`
- `internal/mouse/tracker_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `internal/mouse/tracker.go` | pending, out, mt, Sweep, content, ... |
| `internal/mouse/tracker_test.go` | cleaned, t, z, content, mt, ... |

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (39 cross-edges)
- **docker +4 dirs · Scrape** (4 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (3 cross-edges)
- **ui +4 dirs · len** (3 cross-edges)
- **ui +3 dirs · renderContent** (3 cross-edges)
- **ui +2 dirs · WithHelp** (2 cross-edges)
- **ui +3 dirs · Format** (1 cross-edges)
- **ui +4 dirs · int** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-41")
explore(operation:"context", task:"understand mouse", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
