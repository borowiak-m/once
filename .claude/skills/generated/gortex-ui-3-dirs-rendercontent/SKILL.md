---
name: gortex-ui-3-dirs-rendercontent
description: "Work in the ui +3 dirs · renderContent area — 164 symbols across 10 files (70% cohesion)"
---

# ui +3 dirs · renderContent

164 symbols | 10 files | 70% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `internal/docker/application.go`
- `internal/mouse/tracker.go`
- `internal/ui/confirmation.go`
- `internal/ui/dashboard.go`
- `internal/ui/form.go`
- `internal/ui/help.go`
- `internal/ui/install_app_list.go`
- `internal/ui/popup_help.go`
- `internal/ui/settings_form_environment.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Join, Count, append |
| `internal/docker/application.go` | env, env, s, env, env, ... |
| `internal/mouse/tracker.go` | Mark, name, content |
| `internal/ui/confirmation.go` | cancelStyle, cancelButton, messageView, m, View, ... |
| `internal/ui/dashboard.go` | View, emptyMsg, headerH, headerH, parts, ... |
| `internal/ui/form.go` | field, hasError, buttonParts, i, item, ... |
| `internal/ui/help.go` | Height, items, help, h, rendered, ... |
| `internal/ui/install_app_list.go` | app, items, NewInstallAppList, items, items, ... |
| `internal/ui/popup_help.go` | title, popupHelpChrome, hint, okButton, parts, ... |
| `internal/ui/settings_form_environment.go` | keyWidth, keyStyle, i, renderContent, cancelIdx, ... |

## Entry Points

- `internal/ui/settings_form_environment.go::SettingsFormEnvironment.renderContent`

## Connected Communities

- **ui +2 dirs · Focused** (8 cross-edges)
- **ui +4 dirs · len** (4 cross-edges)
- **ui · environmentPressTab** (4 cross-edges)
- **ui · Form** (3 cross-edges)
- **docker · URL** (2 cross-edges)
- **ui +2 dirs · View · . · scraper** (2 cross-edges)
- **ui +3 dirs · Format** (2 cross-edges)
- **ui +2 dirs · WithHelp** (2 cross-edges)
- **ui +7 dirs · string** (2 cross-edges)
- **ui · styles** (1 cross-edges)
- **mouse** (1 cross-edges)
- **ui +5 dirs** (1 cross-edges)
- **docker +4 dirs · Scrape** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-53")
explore(operation:"context", task:"understand ui +3 dirs · renderContent", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/ui/settings_form_environment.go::SettingsFormEnvironment.renderContent"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
