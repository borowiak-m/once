---
name: gortex-ui-2-dirs-focused
description: "Work in the ui +2 dirs · Focused area — 429 symbols across 16 files (78% cohesion)"
---

# ui +2 dirs · Focused

429 symbols | 16 files | 78% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `internal/docker/namespace.go`
- `internal/ui/app.go`
- `internal/ui/form.go`
- `internal/ui/form_test.go`
- `internal/ui/install_image_form.go`
- `internal/ui/settings.go`
- `internal/ui/settings_form_application.go`
- `internal/ui/settings_form_backups.go`
- `internal/ui/settings_form_base.go`
- `internal/ui/settings_form_email.go`
- `internal/ui/settings_form_environment.go`
- `internal/ui/settings_form_registry.go`
- `internal/ui/settings_form_resources.go`
- `internal/ui/settings_form_test.go`
- `internal/ui/settings_form_updates.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Itoa, Sorted, Atoi, strconv |
| `internal/docker/namespace.go` | n, LoadState, ctx |
| `internal/ui/app.go` | SettingsSectionType |
| `internal/ui/form.go` | f, f, f, ItemCount, OnSubmit, ... |
| `internal/ui/form_test.go` | form, TestFormOnRebuild_NotCalledOnWindowSize, form, form, form, ... |
| `internal/ui/install_image_form.go` | usernameField, imageRef, passwordField, items, closure@77, ... |
| `internal/ui/settings.go` | appState, h, settingsRunActionMsg, section, section, ... |
| `internal/ui/settings_form_application.go` | settings, closure@27, imageField, m, SettingsFormApplication, ... |
| `internal/ui/settings_form_backups.go` | closure@48, autoBackupField, app, m, closure@32, ... |
| `internal/ui/settings_form_base.go` | StatusLine, b |
| `internal/ui/settings_form_email.go` | portField, usernameField, closure@50, settings, passwordField, ... |
| `internal/ui/settings_form_environment.go` | newEnvKeyItem, value, f, closure@38, items, ... |
| `internal/ui/settings_form_registry.go` | m, NewSettingsFormRegistry, settings, closure@55, passwordField, ... |
| `internal/ui/settings_form_resources.go` | NewSettingsFormResources, cpuField, closure@43, settingsFormBase, SettingsFormResources, ... |
| `internal/ui/settings_form_test.go` | form, t, TestSettingsFormApplication_ShiftTabNavigation, t, form, ... |
| `internal/ui/settings_form_updates.go` | closure@42, lastResult, closure@30, app, NewSettingsFormUpdates, ... |

## Entry Points

- `internal/ui/settings_form_test.go::TestSettingsFormRegistry_Submit`

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (123 cross-edges)
- **ui · keyPressMsg** (23 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (15 cross-edges)
- **ui · environmentPressTab** (15 cross-edges)
- **ui · Form** (5 cross-edges)
- **ui · TestWithBackground** (4 cross-edges)
- **ui +3 dirs · renderContent** (4 cross-edges)
- **ui +7 dirs · string** (3 cross-edges)
- **docker +3 dirs · TestBackupDue** (3 cross-edges)
- **ui +2 dirs · WithHelp** (2 cross-edges)
- **ui +3 dirs · Format** (2 cross-edges)
- **ui · TestTextField_DigitsOnly** (2 cross-edges)
- **ui +1 dirs · Update · cli_progress · app** (1 cross-edges)
- **ui +4 dirs · len** (1 cross-edges)
- **ui · TestCheckboxField_DisabledWhen** (1 cross-edges)
- **docker · Update** (1 cross-edges)
- **docker +4 dirs · Scrape** (1 cross-edges)
- **userstats +1 dirs · processLine** (1 cross-edges)
- **bubbles/v2 +1 dirs** (1 cross-edges)
- **ui +2 dirs · View · . · scraper** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-84")
explore(operation:"context", task:"understand ui +2 dirs · Focused", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/ui/settings_form_test.go::TestSettingsFormRegistry_Submit"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
