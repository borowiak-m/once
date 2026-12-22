---
name: gortex-ui-7-dirs-string
description: "Work in the ui +7 dirs · string area — 193 symbols across 23 files (47% cohesion)"
---

# ui +7 dirs · string

193 symbols | 23 files | 47% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `integration/docker_test.go`
- `internal/command/settings_flags.go`
- `internal/docker/proxy.go`
- `internal/docker/registry_auth.go`
- `internal/docker/registry_auth_test.go`
- `internal/docker/scraper.go`
- `internal/docker/scraper_test.go`
- `internal/fsutil/fsutil.go`
- `internal/mouse/tracker.go`
- `internal/service/systemd.go`
- `internal/ui/form.go`
- `internal/ui/install.go`
- `internal/ui/install_activity.go`
- `internal/ui/logo.go`
- `internal/ui/logs.go`
- `internal/ui/progress.go`
- `internal/ui/remove.go`
- `internal/ui/settings.go`
- `internal/ui/settings_form_base.go`
- `internal/ui/settings_form_test.go`
- `internal/ui/styles.go`
- `internal/ui/styles_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | SplitSeq, string, Marshal |
| `integration/docker_test.go` | assertEnvAbsent, envVars, t, key, prefix, ... |
| `internal/command/settings_flags.go` | f, cmd, registryPasswordValue, err, b |
| `internal/docker/proxy.go` | HTTPPort, Marshal, s, err, HTTPSPort, ... |
| `internal/docker/registry_auth.go` | err, ref, encodeAuthConfig, authenticator, err, ... |
| `internal/docker/registry_auth_test.go` | payload, credHelperScript, username, secret |
| `internal/docker/scraper.go` | decoder, streamStats, containerID, s, stats, ... |
| `internal/docker/scraper_test.go` | options, stats, ContainerStats, containerID, m, ... |
| `internal/fsutil/fsutil.go` | rel, err, current, makeDirs, created, ... |
| `internal/mouse/tracker.go` | Sweep, content |
| `internal/service/systemd.go` | ServiceName, name, s |
| `internal/ui/form.go` | value, styleFn, SetValue, f, NewStaticField, ... |
| `internal/ui/install.go` | contentView, middleHeight, centered, m, renderMiddleCentered |
| `internal/ui/install_activity.go` | statusLine, status, status, progressView, m, ... |
| `internal/ui/logo.go` | shineEnd, renderLine, row, line, sb, ... |
| `internal/ui/logs.go` | m, titleLine, filterWidth, viewportHeight, View, ... |
| `internal/ui/progress.go` | style, View, p |
| `internal/ui/remove.go` | titleHeight, helpHeight, contentView, m, errorLine, ... |
| `internal/ui/settings.go` | contentView, statusLine, titleHeight, m, middleHeight, ... |
| `internal/ui/settings_form_base.go` | b, Title |
| `internal/ui/settings_form_test.go` | text, r, form, backupsTypeText |
| `internal/ui/styles.go` | width, TitleRule, line, side, remainder, ... |
| `internal/ui/styles_test.go` | TestTitleRuleNarrowWidth, rule, t |

## Connected Communities

- **docker +11 dirs · Errorf** (5 cross-edges)
- **ui +2 dirs · View · . · scraper** (4 cross-edges)
- **ui +3 dirs · renderContent** (3 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (2 cross-edges)
- **ui +2 dirs · Focused** (2 cross-edges)
- **docker +1 dirs · TestWrapPullError** (2 cross-edges)
- **docker +3 dirs · restoreState** (2 cross-edges)
- **mouse** (2 cross-edges)
- **ui +3 dirs · Format** (1 cross-edges)
- **ui · keyPressMsg** (1 cross-edges)
- **ui +2 dirs · Logs** (1 cross-edges)
- **ui · Progress** (1 cross-edges)
- **ui +7 dirs · github.com/stretchr/testify/ass…** (1 cross-edges)
- **ui +4 dirs · int** (1 cross-edges)
- **ui +2 dirs · View · . · fsutil** (1 cross-edges)
- **ui +4 dirs · len** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-70")
explore(operation:"context", task:"understand ui +7 dirs · string", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
