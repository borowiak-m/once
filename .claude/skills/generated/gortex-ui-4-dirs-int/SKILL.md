---
name: gortex-ui-4-dirs-int
description: "Work in the ui +4 dirs · int area — 160 symbols across 11 files (63% cohesion)"
---

# ui +4 dirs · int

160 symbols | 11 files | 63% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `internal/docker/logs_test.go`
- `internal/docker/scraper_test.go`
- `internal/fsutil/fsutil.go`
- `internal/mouse/lexer.go`
- `internal/mouse/lexer_test.go`
- `internal/mouse/tracker.go`
- `internal/ui/form.go`
- `internal/ui/palette.go`
- `internal/ui/palette_detect.go`
- `internal/ui/palette_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Contains, int, Abs, Color, color |
| `internal/docker/logs_test.go` | p, err, Read, n, r |
| `internal/docker/scraper_test.go` | n, err, Read, p, r |
| `internal/fsutil/fsutil.go` | uid, dir, root, info, err, ... |
| `internal/mouse/lexer.go` | ParseCSIParam, n, s, n, b, ... |
| `internal/mouse/lexer_test.go` | t, TestParseCSIParam |
| `internal/mouse/tracker.go` | y, x, Resolve |
| `internal/ui/form.go` | w, SetWidth, f |
| `internal/ui/palette.go` | FocusOrange, Gradient, c, orangeSample, synthesize, ... |
| `internal/ui/palette_detect.go` | Detected, Colors, colorterm, d, SupportsTrueColor, ... |
| `internal/ui/palette_test.go` | p, TestDefaultPaletteHasANSICodes, p, t, ltLight, ... |

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (21 cross-edges)
- **ui +2 dirs · View · . · scraper** (4 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (4 cross-edges)
- **fsutil +5 dirs** (2 cross-edges)
- **ui +2 dirs · View · . · fsutil** (1 cross-edges)
- **ui · TestSynthesizeTintDarkBackground** (1 cross-edges)
- **mouse** (1 cross-edges)
- **docker +11 dirs · Errorf** (1 cross-edges)
- **ui +4 dirs · len** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-74")
explore(operation:"context", task:"understand ui +4 dirs · int", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
