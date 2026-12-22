---
name: gortex-docker-1-dirs-applicationsettings
description: "Work in the docker +1 dirs · ApplicationSettings area — 108 symbols across 5 files (62% cohesion)"
---

# docker +1 dirs · ApplicationSettings

108 symbols | 5 files | 62% cohesion

## When to Use

Use this skill when working on files in:
- `internal/command/deploy_test.go`
- `internal/command/settings_flags.go`
- `internal/docker/application_settings.go`
- `internal/docker/application_settings_test.go`
- `internal/docker/application_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `internal/command/deploy_test.go` | TestBuildSettingsImageRequired, closure@70, TestBuildSettingsAutoBackupRequiresPath, err, f, ... |
| `internal/command/settings_flags.go` | s, cmd, err, image, err, ... |
| `internal/docker/application_settings.go` | s, v, ApplicationSettings, Resources, Registry, ... |
| `internal/docker/application_settings_test.go` | zeroResources, TestEnvVarsEqualDiffers, none, restored, TestContainerResourcesEqualDiffers, ... |
| `internal/docker/application_test.go` | env, settings, env, settings, TestBuildEnvWithCPULimit, ... |

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (25 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (4 cross-edges)
- **ui +7 dirs · string** (3 cross-edges)
- **ui +4 dirs · len** (1 cross-edges)
- **docker +11 dirs · Errorf** (1 cross-edges)
- **command +1 dirs · TestParseEnvVars** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-15")
explore(operation:"context", task:"understand docker +1 dirs · ApplicationSettings", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
