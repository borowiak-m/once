---
name: gortex-ui-updateinstall
description: "Work in the ui · updateInstall area — 271 symbols across 7 files (81% cohesion)"
---

# ui · updateInstall

271 symbols | 7 files | 81% cohesion

## When to Use

Use this skill when working on files in:
- `internal/ui/app.go`
- `internal/ui/install.go`
- `internal/ui/install_activity.go`
- `internal/ui/install_app_list.go`
- `internal/ui/install_hostname_form.go`
- `internal/ui/install_image_form.go`
- `internal/ui/install_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `internal/ui/app.go` | QuitMsg |
| `internal/ui/install.go` | imageRef, contentView, helpLine, result, viewCurrentScreen, ... |
| `internal/ui/install_activity.go` | InstallActivityFailedMsg, Err |
| `internal/ui/install_app_list.go` | InstallCustomSelectedMsg, InstallAppSelectedMsg, ImageRef |
| `internal/ui/install_hostname_form.go` | InstallHostnameBackMsg |
| `internal/ui/install_image_form.go` | RegistryPassword, ShowsCredentials, RegistryUsername, InstallImageSubmitMsg, ImageRef, ... |
| `internal/ui/install_test.go` | m, ns, m, m, m, ... |

## Entry Points

- `internal/ui/install_test.go::TestInstall_HelpKeyShownOnHostnameScreenNonFirstRun`

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (73 cross-edges)
- **ui +2 dirs · WithHelp** (10 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (7 cross-edges)
- **ui · keyPressMsg** (6 cross-edges)
- **docker +1 dirs · TestWrapPullError** (5 cross-edges)
- **docker +11 dirs · Errorf** (4 cross-edges)
- **ui +7 dirs · string** (3 cross-edges)
- **ui +4 dirs · len** (2 cross-edges)
- **ui · Update · form** (2 cross-edges)
- **ui · renderLogoWithStarfield** (2 cross-edges)
- **ui · Starfield** (1 cross-edges)
- **ui +3 dirs · renderContent** (1 cross-edges)
- **fsutil +5 dirs** (1 cross-edges)
- **ui · Update · install** (1 cross-edges)
- **ui +5 dirs** (1 cross-edges)
- **ui +2 dirs · View · . · scraper** (1 cross-edges)
- **ui · Update · install_image_form** (1 cross-edges)
- **. +2 dirs · main** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-69")
explore(operation:"context", task:"understand ui · updateInstall", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/ui/install_test.go::TestInstall_HelpKeyShownOnHostnameScreenNonFirstRun"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
