---
name: gortex-docker-11-dirs-errorf
description: "Work in the docker +11 dirs · Errorf area — 816 symbols across 38 files (76% cohesion)"
---

# docker +11 dirs · Errorf

816 symbols | 38 files | 76% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:github.com/containerd/errdefs`
- `external-call::dep:github.com/distribution/reference`
- `integration/docker_test.go`
- `internal/background/runner.go`
- `internal/command/background_install.go`
- `internal/command/background_remove.go`
- `internal/command/backup.go`
- `internal/command/cli_progress.go`
- `internal/command/deploy.go`
- `internal/command/keys.go`
- `internal/command/keys_reset.go`
- `internal/command/restore.go`
- `internal/command/root.go`
- `internal/command/self_update.go`
- `internal/command/update.go`
- `internal/docker/application.go`
- `internal/docker/application_backup.go`
- `internal/docker/application_test.go`
- `internal/docker/container.go`
- `internal/docker/errors.go`
- `internal/docker/helpers.go`
- `internal/docker/helpers_test.go`
- `internal/docker/namespace.go`
- `internal/docker/namespace_test.go`
- `internal/docker/progress.go`
- `internal/docker/proxy.go`
- `internal/docker/proxy_test.go`
- `internal/docker/volume.go`
- `internal/docker/volume_test.go`
- `internal/fsutil/fsutil.go`
- `internal/service/service.go`
- `internal/service/systemd.go`
- `internal/ui/install_activity.go`
- `internal/userstats/reader.go`
- `internal/userstats/scraper.go`
- `internal/userstats/store.go`
- `internal/version/updater.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | recover, WithoutCancel, OpenRoot, Executable, ReadDir, ... |
| `external-call::dep:github.com/containerd/errdefs` | github.com/containerd/errdefs |
| `external-call::dep:github.com/distribution/reference` | github.com/distribution/reference |
| `integration/docker_test.go` | ctx, pullImages, img, err, c, ... |
| `internal/background/runner.go` | app, ctx, saveErr, app, err, ... |
| `internal/command/background_install.go` | ctx, exe, b, serviceName, args, ... |
| `internal/command/background_remove.go` | err, err, ctx, svc, run, ... |
| `internal/command/backup.go` | run, closure@40, filename, cmd, args, ... |
| `internal/command/cli_progress.go` | err, closure@50, runErr, p, isTerminal, ... |
| `internal/command/deploy.go` | args, err, err, name, app, ... |
| `internal/command/keys.go` | change, changeKeys, host, err, ns, ... |
| `internal/command/keys_reset.go` | run, k, cmd, args, closure@37, ... |
| `internal/command/restore.go` | filename, args, ns, err, file, ... |
| `internal/command/root.go` | err, host, ns, err, withApplication, ... |
| `internal/command/self_update.go` | cmd, selfUpdateCommand, closure@19, u, newSelfUpdateCommand |
| `internal/command/update.go` | oldSettings, u, app, image, currentHost, ... |
| `internal/docker/application.go` | resp, Volume, err, pullImage, env, ... |
| `internal/docker/application_backup.go` | backup, err, ctx, TrimBackups, err, ... |
| `internal/docker/application_test.go` | TestVerifyHTTP_NoHost, err, app, t |
| `internal/docker/container.go` | err, c, ctx, err, execResp, ... |
| `internal/docker/errors.go` | fragment, err, msg, err, pullErrorMayNeedAuth, ... |
| `internal/docker/helpers.go` | path, NameFromImageRef, ContainerRandomID, err, parts, ... |
| `internal/docker/helpers_test.go` | TestNameFromImageRef, t |
| `internal/docker/namespace.go` | proxy, err, state, app, err, ... |
| `internal/docker/namespace_test.go` | err, name2, name, TestUniqueName, t, ... |
| `internal/docker/progress.go` | DeployProgressCallback |
| `internal/docker/proxy.go` | containerName, p, ctx, err, containerName, ... |
| `internal/docker/proxy_test.go` | TestProxyContainerName, ns, ns2, proxy2, t, ... |
| `internal/docker/volume.go` | name, v, ctx, ctx, settings, ... |
| `internal/docker/volume_test.go` | err, TestVolumeSettingsMarshalRoundTrip, restored, t, original |
| `internal/fsutil/fsutil.go` | openInDir, err, err, err, path, ... |
| `internal/service/service.go` | New, Service |
| `internal/service/systemd.go` | namespace, ctx, systemctl, ctx, name, ... |
| `internal/ui/install_activity.go` | ctx, err, err, hostname, startInstall, ... |
| `internal/userstats/reader.go` | r, summary, err, ctx, Scrape |
| `internal/userstats/scraper.go` | err, err, summaryBytes, c, flush, ... |
| `internal/userstats/store.go` | c, BucketStore, store, ctx, data, ... |
| `internal/version/updater.go` | Read, n, githubToken, release, Updater, ... |

## Entry Points

- `internal/command/deploy.go::deployCommand.run`
- `internal/command/background_install.go::backgroundInstallCommand.run`
- `internal/docker/proxy.go::Proxy.SaveState`
- `internal/command/background_remove.go::backgroundUninstallCommand.run`
- `internal/docker/proxy.go::Proxy.LoadState`

## Connected Communities

- **docker +11 dirs · github.com/stretchr/testify/req…** (51 cross-edges)
- **ui +7 dirs · github.com/stretchr/testify/ass…** (14 cross-edges)
- **fsutil +5 dirs** (11 cross-edges)
- **ui +3 dirs · Format** (9 cross-edges)
- **ui +7 dirs · string** (7 cross-edges)
- **docker · TestHostInUse** (6 cross-edges)
- **docker +3 dirs · TestBackupDue** (5 cross-edges)
- **metrics +2 dirs** (5 cross-edges)
- **ui +4 dirs · len** (4 cross-edges)
- **ui +3 dirs · renderContent** (4 cross-edges)
- **docker +3 dirs · restoreState** (4 cross-edges)
- **docker +1 dirs · TestWrapPullError** (3 cross-edges)
- **userstats +1 dirs · decodeStore** (3 cross-edges)
- **docker +1 dirs · containerAppName** (3 cross-edges)
- **docker +4 dirs · uint64** (2 cross-edges)
- **. +1 dirs · assertOwnership** (2 cross-edges)
- **docker · execInContainer** (2 cross-edges)
- **docker +4 dirs · Scrape** (2 cross-edges)
- **docker +1 dirs · ApplicationSettings** (2 cross-edges)
- **docker +2 dirs** (2 cross-edges)
- **. +2 dirs · streamLogs** (2 cross-edges)
- **ui +2 dirs · View · . · scraper** (2 cross-edges)
- **docker +1 dirs · randomID** (2 cross-edges)
- **docker +1 dirs · TestEnsureKeys** (2 cross-edges)
- **docker · URL** (2 cross-edges)
- **ui +5 dirs** (2 cross-edges)
- **. +1 dirs · Install** (1 cross-edges)
- **docker · TestRegistryAuthFor** (1 cross-edges)
- **docker +3 dirs · demuxAndScan** (1 cross-edges)
- **ui +2 dirs · Logs** (1 cross-edges)
- **docker · Add** (1 cross-edges)
- **docker +1 dirs · parseBackupTime** (1 cross-edges)
- **ui · TestWithBackground** (1 cross-edges)
- **. +3 dirs · execAttachedInContainer** (1 cross-edges)
- **userstats +1 dirs · processLine** (1 cross-edges)
- **docker · TestApplicationByHost** (1 cross-edges)
- **ui +4 dirs · int** (1 cross-edges)
- **ui +1 dirs · Update · cli_progress · app** (1 cross-edges)
- **ui +2 dirs · WithHelp** (1 cross-edges)
- **docker · Update** (1 cross-edges)
- **version +1 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-125")
explore(operation:"context", task:"understand docker +11 dirs · Errorf", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/command/deploy.go::deployCommand.run"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
