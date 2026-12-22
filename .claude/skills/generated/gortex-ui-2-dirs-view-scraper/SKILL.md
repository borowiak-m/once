---
name: gortex-ui-2-dirs-view-scraper
description: "Work in the ui +2 dirs · View · . · scraper area — 456 symbols across 21 files (77% cohesion)"
---

# ui +2 dirs · View · . · scraper

456 symbols | 21 files | 77% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `internal/docker/scraper.go`
- `internal/docker/scraper_test.go`
- `internal/ui/actions_menu.go`
- `internal/ui/chart.go`
- `internal/ui/chart_scale.go`
- `internal/ui/chart_scale_test.go`
- `internal/ui/chart_test.go`
- `internal/ui/dashboard.go`
- `internal/ui/dashboard_header.go`
- `internal/ui/dashboard_header_test.go`
- `internal/ui/dashboard_panel.go`
- `internal/ui/dashboard_panel_test.go`
- `internal/ui/install.go`
- `internal/ui/metric_card.go`
- `internal/ui/metric_card_test.go`
- `internal/ui/palette.go`
- `internal/ui/settings_form_environment.go`
- `internal/ui/starfield.go`
- `internal/ui/styles.go`
- `internal/ui/styles_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | max, Reverse, Mod, float64, min, ... |
| `internal/docker/scraper.go` | systemDelta, calculateCPUPercent, stats, cpuDelta |
| `internal/docker/scraper_test.go` | TestCalculateCPUPercent, stats, t, TestCalculateCPUPercentZeroDelta, stats, ... |
| `internal/ui/actions_menu.go` | menuView, titleStyle, m, content, helpLine, ... |
| `internal/ui/chart.go` | sum, innerWidth, labelWidth, dataIdxRight, t, ... |
| `internal/ui/chart_scale.go` | Max, Memory, Traffic, ChartScale, max, ... |
| `internal/ui/chart_scale_test.go` | s, TestNewChartScale, s, t |
| `internal/ui/chart_test.go` | data, t, t, t, data, ... |
| `internal/ui/dashboard.go` | m, traffic, maxTraffic, maxTraffic, computeScales, ... |
| `internal/ui/dashboard_header.go` | i, contentRows, lines, bytes, content, ... |
| `internal/ui/dashboard_header_test.go` | TestFormatDiskSize, t |
| `internal/ui/dashboard_panel.go` | peakPos, errData, ch, filled, reqData, ... |
| `internal/ui/dashboard_panel_test.go` | t, TestRenderBarZeroWidth |
| `internal/ui/install.go` | helpHeight, m, titleHeight, middleHeight |
| `internal/ui/metric_card.go` | valueLine, scaleMax, valueLine, current, barStr, ... |
| `internal/ui/metric_card_test.go` | t, TestMetricCardViewContainsPeak, card, view, card, ... |
| `internal/ui/palette.go` | c, synthesizeOrange, l, blue, c, ... |
| `internal/ui/settings_form_environment.go` | m, keyWidth, valueWidth, setFieldWidths, totalWidth, ... |
| `internal/ui/starfield.go` | step, centerY, subW, sy, sx, ... |
| `internal/ui/styles.go` | width, titleLen, fill, boxTop, inner, ... |
| `internal/ui/styles_test.go` | t, t, t, side, TestPadOrTruncate, ... |

## Entry Points

- `internal/ui/metric_card.go::MetricCard.View`

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (40 cross-edges)
- **ui +4 dirs · len** (21 cross-edges)
- **ui +3 dirs · Format** (19 cross-edges)
- **docker +4 dirs · Scrape** (11 cross-edges)
- **ui +3 dirs · renderContent** (8 cross-edges)
- **ui +2 dirs · View · . · fsutil** (7 cross-edges)
- **ui +4 dirs · int** (4 cross-edges)
- **ui +2 dirs · Focused** (3 cross-edges)
- **ui +2 dirs · WithHelp** (2 cross-edges)
- **ui +1 dirs · View** (1 cross-edges)
- **gopsutil/v4 +2 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-49")
explore(operation:"context", task:"understand ui +2 dirs · View · . · scraper", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/ui/metric_card.go::MetricCard.View"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
