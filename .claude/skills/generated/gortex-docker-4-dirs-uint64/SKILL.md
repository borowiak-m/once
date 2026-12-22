---
name: gortex-docker-4-dirs-uint64
description: "Work in the docker +4 dirs · uint64 area — 130 symbols across 10 files (72% cohesion)"
---

# docker +4 dirs · uint64

130 symbols | 10 files | 72% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:github.com/axiomhq/hyperloglog`
- `internal/docker/logs.go`
- `internal/docker/logs_test.go`
- `internal/docker/scraper_test.go`
- `internal/system/disk.go`
- `internal/system/scraper_test.go`
- `internal/userstats/reader_test.go`
- `internal/userstats/store.go`
- `internal/userstats/store_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Statfs, uint64, syscall, rune |
| `external-call::dep:github.com/axiomhq/hyperloglog` | github.com/axiomhq/hyperloglog |
| `internal/docker/logs.go` | Count, Version, line, s, logsClient, ... |
| `internal/docker/logs_test.go` | t, t, lines, s, TestLogStreamerRingBufferWrap, ... |
| `internal/docker/scraper_test.go` | memoryBytes, cpuPercent, cpuDelta, makeStats, systemDelta |
| `internal/system/disk.go` | free, used, total, statDisk, total, ... |
| `internal/system/scraper_test.go` | s, t, samples, TestScrapeCollectsMemory |
| `internal/userstats/reader_test.go` | TestReaderFetch, t, stats, r |
| `internal/userstats/store.go` | svc, sketch7d, computeSummary, currentHour, cutoff24h, ... |
| `internal/userstats/store_test.go` | store, svc, TestComputeSummary, TestComputeSummaryExpiredBuckets, closure@66, ... |

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (29 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (6 cross-edges)
- **docker +3 dirs · TestBackupDue** (4 cross-edges)
- **docker · Add** (3 cross-edges)
- **ui +7 dirs · string** (2 cross-edges)
- **ui +4 dirs · len** (2 cross-edges)
- **gopsutil/v4 +2 dirs** (2 cross-edges)
- **ui +2 dirs · View · . · scraper** (1 cross-edges)
- **userstats** (1 cross-edges)
- **ui +1 dirs · View** (1 cross-edges)
- **docker +4 dirs · Scrape** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-25")
explore(operation:"context", task:"understand docker +4 dirs · uint64", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
