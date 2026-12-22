---
name: gortex-command-1-dirs-newrootcommand
description: "Work in the command +1 dirs · NewRootCommand area — 142 symbols across 16 files (85% cohesion)"
---

# command +1 dirs · NewRootCommand

142 symbols | 16 files | 85% cohesion

## When to Use

Use this skill when working on files in:
- `external-call::dep:github.com/spf13/cobra`
- `internal/command/backup.go`
- `internal/command/deploy.go`
- `internal/command/exec.go`
- `internal/command/keys.go`
- `internal/command/keys_reset.go`
- `internal/command/keys_set.go`
- `internal/command/list.go`
- `internal/command/remove.go`
- `internal/command/restore.go`
- `internal/command/root.go`
- `internal/command/start.go`
- `internal/command/stop.go`
- `internal/command/teardown.go`
- `internal/command/update.go`
- `internal/command/version.go`

## Key Files

| File | Symbols |
|------|---------|
| `external-call::dep:github.com/spf13/cobra` | github.com/spf13/cobra |
| `internal/command/backup.go` | cmd, b, backupCommand, newBackupCommand |
| `internal/command/deploy.go` | cmd, newDeployCommand, deployCommand, flags, d |
| `internal/command/exec.go` | args, e, ns, ctx, commandArgs, ... |
| `internal/command/keys.go` | keysCommand, newKeysCommand, k, cmd |
| `internal/command/keys_reset.go` | secretKeyBase, cmd, newKeysResetCommand, vapid, keysResetCommand, ... |
| `internal/command/keys_set.go` | args, k, k, run, cmd, ... |
| `internal/command/list.go` | status, l, cmd, ns, status, ... |
| `internal/command/remove.go` | newRemoveCommand, closure@35, r, err, removeCommand, ... |
| `internal/command/restore.go` | newRestoreCommand, r, cmd, restoreCommand |
| `internal/command/root.go` | installImageRef, NewRootCommand, cmd, fn, closure@32, ... |
| `internal/command/start.go` | newStartCommand, closure@32, ctx, host, startCommand, ... |
| `internal/command/stop.go` | stopCommand, s, host, newStopCommand, cmd, ... |
| `internal/command/teardown.go` | args, removeData, ctx, cmd, t, ... |
| `internal/command/update.go` | newUpdateCommand, image, updateCommand, cmd, flags, ... |
| `internal/command/version.go` | newVersionCommand, versionCommand, closure@21, v, cmd |

## Entry Points

- `internal/command/root.go::NewRootCommand`

## Connected Communities

- **docker +11 dirs · Errorf** (16 cross-edges)
- **docker +11 dirs · github.com/stretchr/testify/req…** (4 cross-edges)
- **ui +7 dirs · github.com/stretchr/testify/ass…** (2 cross-edges)
- **docker +1 dirs · TestWrapPullError** (1 cross-edges)
- **docker · URL** (1 cross-edges)
- **ui +5 dirs** (1 cross-edges)
- **command · newBackgroundCommand** (1 cross-edges)
- **. +1 dirs · ToLogFile** (1 cross-edges)
- **ui · TestWithBackground** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-7")
explore(operation:"context", task:"understand command +1 dirs · NewRootCommand", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/command/root.go::NewRootCommand"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
