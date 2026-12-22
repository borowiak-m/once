---
name: gortex-metrics-2-dirs
description: "Work in the metrics +2 dirs area — 155 symbols across 4 files (78% cohesion)"
---

# metrics +2 dirs

155 symbols | 4 files | 78% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:github.com/prometheus/common/expfmt`
- `internal/metrics/scraper.go`
- `internal/metrics/scraper_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | NotFound, int64, Sscanf |
| `external-call::dep:github.com/prometheus/common/expfmt` | github.com/prometheus/common/expfmt |
| `internal/metrics/scraper.go` | ok, ok, data, counters, s, ... |
| `internal/metrics/scraper_test.go` | samples, samples2, scraper, closure@255, TestMetricsScraperMultipleServices, ... |

## Entry Points

- `internal/metrics/scraper_test.go::TestMetricsScraperScrape`

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (31 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (8 cross-edges)
- **metrics +4 dirs** (8 cross-edges)
- **docker +11 dirs · Errorf** (4 cross-edges)
- **docker +4 dirs · Scrape** (4 cross-edges)
- **ui +3 dirs · Format** (3 cross-edges)
- **ui +4 dirs · len** (3 cross-edges)
- **ui +2 dirs · View · . · scraper** (2 cross-edges)
- **docker +2 dirs** (1 cross-edges)
- **docker +3 dirs · TestBackupDue** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-38")
explore(operation:"context", task:"understand metrics +2 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/metrics/scraper_test.go::TestMetricsScraperScrape"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
