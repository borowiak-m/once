---
name: gortex-fsutil-5-dirs
description: "Work in the fsutil +5 dirs area — 184 symbols across 8 files (74% cohesion)"
---

# fsutil +5 dirs

184 symbols | 8 files | 74% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `integration/docker_test.go`
- `internal/docker/application_backup_test.go`
- `internal/fsutil/fsutil.go`
- `internal/fsutil/fsutil_test.go`
- `internal/logging/log.go`
- `internal/version/updater.go`
- `internal/version/updater_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Stat, ReadFile, Rename, Join, FileMode, ... |
| `integration/docker_test.go` | htpasswdPath, ctx, entry, startAuthedLocalRegistry, t |
| `internal/docker/application_backup_test.go` | createFile, unrelatedFile, oldTime, t, TestTrimBackups, ... |
| `internal/fsutil/fsutil.go` | CreateFile, path |
| `internal/fsutil/fsutil_test.go` | f, TestCreateFile_DoesNotChownThirdPartyDirectorySwappedInAfterMkdir, done, path, info, ... |
| `internal/logging/log.go` | home, err, dir, stateDir |
| `internal/version/updater.go` | u, execPath, err, oldPath, replaceBinary, ... |
| `internal/version/updater_test.go` | content, got, fakeBinary, assets, t, ... |

## Entry Points

- `internal/docker/application_backup_test.go::TestTrimBackups`

## Connected Communities

- **docker +11 dirs · github.com/stretchr/testify/req…** (45 cross-edges)
- **ui +7 dirs · github.com/stretchr/testify/ass…** (19 cross-edges)
- **docker +11 dirs · Errorf** (8 cross-edges)
- **ui +3 dirs · Format** (4 cross-edges)
- **version +1 dirs** (3 cross-edges)
- **docker +3 dirs · TestBackupDue** (2 cross-edges)
- **metrics +4 dirs** (2 cross-edges)
- **docker · Add** (2 cross-edges)
- **ui +4 dirs · int** (1 cross-edges)
- **docker +4 dirs · Scrape** (1 cross-edges)
- **ui +7 dirs · string** (1 cross-edges)
- **. +1 dirs · Watch** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-131")
explore(operation:"context", task:"understand fsutil +5 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/docker/application_backup_test.go::TestTrimBackups"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
