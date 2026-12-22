---
name: gortex-docker-11-dirs-github-com-stretchr-testify-req
description: "Work in the docker +11 dirs · github.com/stretchr/testify/req… area — 819 symbols across 28 files (74% cohesion)"
---

# docker +11 dirs · github.com/stretchr/testify/req…

819 symbols | 28 files | 74% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:github.com/google/go-containerregistry/pkg/name`
- `external-call::dep:github.com/google/go-containerregistry/pkg/v1/mutate`
- `external-call::dep:github.com/google/go-containerregistry/pkg/v1/remote`
- `external-call::dep:github.com/google/go-containerregistry/pkg/v1/tarball`
- `external-call::dep:github.com/moby/moby/api/types/network`
- `external-call::dep:github.com/moby/moby/client`
- `external-call::dep:github.com/stretchr/testify/require`
- `integration/docker_test.go`
- `internal/command/deploy_test.go`
- `internal/command/root_test.go`
- `internal/command/settings_flags.go`
- `internal/command/update_test.go`
- `internal/docker/application.go`
- `internal/docker/application_backup.go`
- `internal/docker/application_backup_test.go`
- `internal/docker/application_test.go`
- `internal/docker/container.go`
- `internal/docker/logs_test.go`
- `internal/docker/namespace.go`
- `internal/docker/namespace_test.go`
- `internal/docker/proxy.go`
- `internal/docker/registry_auth.go`
- `internal/docker/registry_auth_test.go`
- `internal/fsutil/fsutil_test.go`
- `internal/ui/dashboard.go`
- `internal/ui/settings_form_backups.go`
- `internal/userstats/store_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Listen, NewReader, maps, bytes, NewReader, ... |
| `external-call::dep:github.com/google/go-containerregistry/pkg/name` | github.com/google/go-containerregistry/pkg/name |
| `external-call::dep:github.com/google/go-containerregistry/pkg/v1/mutate` | github.com/google/go-containerregistry/pkg/v1/mutate |
| `external-call::dep:github.com/google/go-containerregistry/pkg/v1/remote` | github.com/google/go-containerregistry/pkg/v1/remote |
| `external-call::dep:github.com/google/go-containerregistry/pkg/v1/tarball` | github.com/google/go-containerregistry/pkg/v1/tarball |
| `external-call::dep:github.com/moby/moby/api/types/network` | github.com/moby/moby/api/types/network |
| `external-call::dep:github.com/moby/moby/client` | github.com/moby/moby/client |
| `external-call::dep:github.com/stretchr/testify/require` | github.com/stretchr/testify/require |
| `integration/docker_test.go` | cancel, ns, TestBackupHookBehavior, restoredName, ns, ... |
| `internal/command/deploy_test.go` | newCmd, closure@127, closure@119, closure@135, closure@108, ... |
| `internal/command/root_test.go` | err, t, TestWithApplicationFound, closure@19, TestWithApplicationNotFound, ... |
| `internal/command/settings_flags.go` | usernameChanged, register, err, cmd, err, ... |
| `internal/command/update_test.go` | closure@53, closure@130, closure@208, closure@39, closure@163, ... |
| `internal/docker/application.go` | removeData, Remove, ctx, c, VerifyHTTPOrRemove, ... |
| `internal/docker/application_backup.go` | err, data, closure@67, tw, closure@424, ... |
| `internal/docker/application_backup_test.go` | TestBackupToFile_EmptyDir, err, src, app, t, ... |
| `internal/docker/application_test.go` | app, t, err, TestVerifyHTTP_Unreachable |
| `internal/docker/container.go` | Error, e |
| `internal/docker/logs_test.go` | m, Close, options, ContainerInspect, r, ... |
| `internal/docker/namespace.go` | opt, Proxy, c, ctx, name, ... |
| `internal/docker/namespace_test.go` | TestApplicationLookup, t, ns |
| `internal/docker/proxy.go` | err, info, p, err, httpsPortTCP, ... |
| `internal/docker/registry_auth.go` | RegistryHost, err, ref, imageRef |
| `internal/docker/registry_auth_test.go` | TestRegistryHost, err, t, host, err, ... |
| `internal/fsutil/fsutil_test.go` | content, TestOpenFile_AppendsToExisting, path, err, t, ... |
| `internal/ui/dashboard.go` | err, m, app, closure@294, runStartStop, ... |
| `internal/ui/settings_form_backups.go` | dir, app, runBackup |
| `internal/userstats/store_test.go` | err, original, err, data, sketch, ... |

## Entry Points

- `internal/command/update_test.go::TestApplyChanges`
- `internal/command/deploy_test.go::TestBuildSettingsRegistry`
- `integration/docker_test.go::TestRestore`
- `integration/docker_test.go::TestDeployWithSettings`
- `integration/docker_test.go::TestBackupHookBehavior`

## Connected Communities

- **ui +7 dirs · github.com/stretchr/testify/ass…** (156 cross-edges)
- **docker +11 dirs · Errorf** (59 cross-edges)
- **fsutil +5 dirs** (13 cross-edges)
- **ui +3 dirs · Format** (11 cross-edges)
- **docker +1 dirs · ApplicationSettings** (9 cross-edges)
- **docker +3 dirs · restoreState** (9 cross-edges)
- **ui +7 dirs · string** (8 cross-edges)
- **ui +4 dirs · len** (8 cross-edges)
- **docker · TestHostInUse** (8 cross-edges)
- **metrics +2 dirs** (6 cross-edges)
- **ui +3 dirs · renderContent** (4 cross-edges)
- **docker +4 dirs · Scrape** (4 cross-edges)
- **docker · TestApplicationByHost** (4 cross-edges)
- **docker +1 dirs · containerAppName** (3 cross-edges)
- **docker · Add** (2 cross-edges)
- **docker · Update** (2 cross-edges)
- **docker +4 dirs · uint64** (2 cross-edges)
- **ui +5 dirs** (2 cross-edges)
- **userstats +1 dirs · decodeStore** (2 cross-edges)
- **docker +2 dirs** (2 cross-edges)
- **ui +2 dirs · View · . · fsutil** (2 cross-edges)
- **docker +1 dirs · randomID** (1 cross-edges)
- **. +3 dirs · execAttachedInContainer** (1 cross-edges)
- **. +1 dirs · Watch** (1 cross-edges)
- **command +1 dirs · TestParseEnvVars** (1 cross-edges)
- **docker +1 dirs · TestWrapPullError** (1 cross-edges)
- **docker +3 dirs · TestBackupDue** (1 cross-edges)
- **ui +2 dirs · Focused** (1 cross-edges)
- **ui +4 dirs · int** (1 cross-edges)
- **. +1 dirs · sortApplications** (1 cross-edges)
- **command +1 dirs · ExitCode** (1 cross-edges)
- **. +1 dirs · TestUIInstallAndManageApp** (1 cross-edges)
- **userstats +1 dirs · processLine** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-9")
explore(operation:"context", task:"understand docker +11 dirs · github.com/stretchr/testify/req…", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/command/update_test.go::TestApplyChanges"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
