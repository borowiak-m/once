---
name: gortex-ui-2-dirs-withhelp
description: "Work in the ui +2 dirs · WithHelp area — 245 symbols across 15 files (75% cohesion)"
---

# ui +2 dirs · WithHelp

245 symbols | 15 files | 75% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:github.com/charmbracelet/x/ansi`
- `internal/ui/actions_menu.go`
- `internal/ui/actions_menu_test.go`
- `internal/ui/dashboard_panel_test.go`
- `internal/ui/help.go`
- `internal/ui/help_test.go`
- `internal/ui/install.go`
- `internal/ui/keys.go`
- `internal/ui/menu.go`
- `internal/ui/menu_test.go`
- `internal/ui/settings_menu.go`
- `internal/ui/settings_menu_test.go`
- `internal/ui/styles.go`
- `internal/ui/styles_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Index, Split, HasSuffix |
| `external-call::dep:github.com/charmbracelet/x/ansi` | github.com/charmbracelet/x/ansi |
| `internal/ui/actions_menu.go` | app, NewActionsMenu, startStopLabel, h, startStopLabel |
| `internal/ui/actions_menu_test.go` | line, titleOffset, m, app, app, ... |
| `internal/ui/dashboard_panel_test.go` | lines, TestDashboardPanelViewHasThreeLines, panel, t, view |
| `internal/ui/help.go` | w, h, h, bindings, NewHelp, ... |
| `internal/ui/help_test.go` | t, h, result, TestHelp_RenderWraps, h, ... |
| `internal/ui/install.go` | content, updateHelpBindings, m |
| `internal/ui/keys.go` | NewKeyBinding, WithHelp, b, k, keys, ... |
| `internal/ui/menu.go` | w, width, maxLabel, w, minWidth, ... |
| `internal/ui/menu_test.go` | TestMenu_CentersItemsWithoutShortcuts, menu, menu, TestMenu_MinWidthFloorForShortcuts, t, ... |
| `internal/ui/settings_menu.go` | app, h, NewSettingsMenu |
| `internal/ui/settings_menu_test.go` | t, i, lines, i, m, ... |
| `internal/ui/styles.go` | leftOffset, seq, height, fgHeight, state, ... |
| `internal/ui/styles_test.go` | bg, fg, lines, result, t, ... |

## Entry Points

- `internal/ui/settings_menu.go::NewSettingsMenu`

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (40 cross-edges)
- **ui +4 dirs · len** (13 cross-edges)
- **ui +4 dirs · int** (9 cross-edges)
- **ui +3 dirs · renderContent** (8 cross-edges)
- **ui +1 dirs · Update · key** (5 cross-edges)
- **ui +2 dirs · View · . · scraper** (4 cross-edges)
- **ui +2 dirs · View · . · fsutil** (4 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (4 cross-edges)
- **docker +3 dirs · restoreState** (2 cross-edges)
- **ui · keyPressMsg** (2 cross-edges)
- **docker +4 dirs · Scrape** (1 cross-edges)
- **ui · Update · settings_menu** (1 cross-edges)
- **docker +1 dirs · TestWrapPullError** (1 cross-edges)
- **ui +2 dirs · Focused** (1 cross-edges)
- **ui · Install** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-87")
explore(operation:"context", task:"understand ui +2 dirs · WithHelp", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/ui/settings_menu.go::NewSettingsMenu"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
