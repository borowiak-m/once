---
name: gortex-ui-4-dirs-len
description: "Work in the ui +4 dirs · len area — 109 symbols across 10 files (55% cohesion)"
---

# ui +4 dirs · len

109 symbols | 10 files | 55% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `internal/docker/ring_buffer.go`
- `internal/mouse/lexer.go`
- `internal/system/scraper.go`
- `internal/system/scraper_test.go`
- `internal/ui/logo.go`
- `internal/ui/metric_card.go`
- `internal/ui/palette.go`
- `internal/ui/palette_detect.go`
- `internal/ui/palette_detect_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | ParseUint, IndexByte, len |
| `internal/docker/ring_buffer.go` | idx, startIdx, FetchOldestFirst, b, i, ... |
| `internal/mouse/lexer.go` | Lexer, i, paramStart, Final, pos, ... |
| `internal/system/scraper.go` | DiskUsed, idx, CPUPercent, DiskErr, MemTotal, ... |
| `internal/system/scraper_test.go` | bufSize, s, t, t, t, ... |
| `internal/ui/logo.go` | maxWidth, lines, line, maxWidth, NewLogo, ... |
| `internal/ui/metric_card.go` | Color, HealthState, h |
| `internal/ui/palette.go` | HealthColor, p, h |
| `internal/ui/palette_detect.go` | r, ok, parse, ok, parts, ... |
| `internal/ui/palette_detect_test.go` | t, ok, ok, ok, TestParseRGBInvalid |

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (10 cross-edges)
- **ui +2 dirs · View · . · scraper** (5 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (3 cross-edges)
- **docker +4 dirs · Scrape** (3 cross-edges)
- **gopsutil/v4 +2 dirs** (1 cross-edges)
- **ui +2 dirs · WithHelp** (1 cross-edges)
- **docker +3 dirs · restoreState** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-46")
explore(operation:"context", task:"understand ui +4 dirs · len", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
