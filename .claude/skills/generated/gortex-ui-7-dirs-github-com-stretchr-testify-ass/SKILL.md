---
name: gortex-ui-7-dirs-github-com-stretchr-testify-ass
description: "Work in the ui +7 dirs · github.com/stretchr/testify/ass… area — 590 symbols across 43 files (59% cohesion)"
---

# ui +7 dirs · github.com/stretchr/testify/ass…

590 symbols | 43 files | 59% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:github.com/stretchr/testify/assert`
- `internal/background/runner_test.go`
- `internal/command/exec.go`
- `internal/command/exec_test.go`
- `internal/docker/application_backup_test.go`
- `internal/docker/application_settings.go`
- `internal/docker/application_settings_test.go`
- `internal/docker/application_test.go`
- `internal/docker/helpers.go`
- `internal/docker/helpers_test.go`
- `internal/docker/logs_test.go`
- `internal/docker/namespace_test.go`
- `internal/docker/ring_buffer_test.go`
- `internal/docker/scraper_test.go`
- `internal/docker/state_test.go`
- `internal/docker/volume_test.go`
- `internal/metrics/scraper_test.go`
- `internal/mouse/lexer.go`
- `internal/mouse/lexer_test.go`
- `internal/mouse/tracker.go`
- `internal/mouse/tracker_test.go`
- `internal/ui/chart_scale.go`
- `internal/ui/chart_scale_test.go`
- `internal/ui/chart_test.go`
- `internal/ui/confirmation_test.go`
- `internal/ui/dashboard_header_test.go`
- `internal/ui/dashboard_panel.go`
- `internal/ui/dashboard_panel_test.go`
- `internal/ui/dashboard_test.go`
- `internal/ui/help_test.go`
- `internal/ui/install_app_list.go`
- `internal/ui/install_app_list_test.go`
- `internal/ui/install_test.go`
- `internal/ui/logs_test.go`
- `internal/ui/metric_card.go`
- `internal/ui/metric_card_test.go`
- `internal/ui/palette_detect.go`
- `internal/ui/palette_detect_test.go`
- `internal/ui/palette_test.go`
- `internal/ui/settings_form_test.go`
- `internal/ui/settings_test.go`
- `internal/ui/styles_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Index, byte, Ceil, math |
| `external-call::dep:github.com/stretchr/testify/assert` | github.com/stretchr/testify/assert |
| `internal/background/runner_test.go` | t, TestCheckInterval |
| `internal/command/exec.go` | commandArgs, commandArgs, splitExecArgs, args |
| `internal/command/exec_test.go` | commandArgs, TestSplitExecArgsRequiresCommand, t, err, t, ... |
| `internal/docker/application_backup_test.go` | ok, name, app, TestBackupName, t |
| `internal/docker/application_settings.go` | vapid, priv, pub, privateKey, Regenerate, ... |
| `internal/docker/application_settings_test.go` | err, original, err, t, t, ... |
| `internal/docker/application_test.go` | generated, settings, e, t, env, ... |
| `internal/docker/helpers.go` | host, IsLocalhost |
| `internal/docker/helpers_test.go` | TestIsLocalhost, found, after, t, after, ... |
| `internal/docker/logs_test.go` | s, t, TestLogStreamerScanLinesTTY, client, lines |
| `internal/docker/namespace_test.go` | ns, t, app, TestNewApplicationDoesNotAffectNamespace |
| `internal/docker/ring_buffer_test.go` | i, newest, TestRingBufferWrap, t, b, ... |
| `internal/docker/scraper_test.go` | samples, TestScraperRingBufferWrap, s, t, i |
| `internal/docker/state_test.go` | t, TestRecordUpdate, TestRecordBackup, closure@85, closure@66, ... |
| `internal/docker/volume_test.go` | err, t, restored, TestVolumeSettingsUnmarshalLegacyLabel |
| `internal/metrics/scraper_test.go` | input, counters, err, scraper, t, ... |
| `internal/mouse/lexer.go` | l, NewLexer, input, Next, ch |
| `internal/mouse/lexer_test.go` | closure@52, closure@10, closure@120, closure@135, closure@72, ... |
| `internal/mouse/tracker.go` | y, endY, startY, zone, startX, ... |
| `internal/mouse/tracker_test.go` | z, TestSweep_NestedTargets, z, t, content, ... |
| `internal/ui/chart_scale.go` | niceMax, raw, step, unit, step, ... |
| `internal/ui/chart_scale_test.go` | t, t, TestNiceMaxBytes, t, TestNiceMaxCount, ... |
| `internal/ui/chart_test.go` | t, output, TestChartViewContainsBorders, data, chart |
| `internal/ui/confirmation_test.go` | c, view, t, TestConfirmation_ViewShowsMessageAndButtons |
| `internal/ui/dashboard_header_test.go` | TestDashboardHeader_WideTerminalShown, h, t, view |
| `internal/ui/dashboard_panel.go` | formatDuration, hours, days, hours, mins, ... |
| `internal/ui/dashboard_panel_test.go` | view, view, panel, view, view, ... |
| `internal/ui/dashboard_test.go` | closure@25, closure@18, TestFormatDuration, closure@39, closure@32, ... |
| `internal/ui/help_test.go` | t, TestHelp_RenderBasic, bindings, h, result |
| `internal/ui/install_app_list.go` | app, s, expandAlias |
| `internal/ui/install_app_list_test.go` | ok, ok, t, t, list, ... |
| `internal/ui/install_test.go` | ok, ok, line, ok, t, ... |
| `internal/ui/logs_test.go` | TestLogsFilterMatchesCaseInsensitive, t, m, lines, line, ... |
| `internal/ui/metric_card.go` | t, pct, Health |
| `internal/ui/metric_card_test.go` | t, view, card, thresholds, TestMetricCardViewContainsBorders, ... |
| `internal/ui/palette_detect.go` | end, findDA1, findOSCEnd, buf, processBuffer, ... |
| `internal/ui/palette_detect_test.go` | r, ch, ch, da1, TestParseOSCBackground, ... |
| `internal/ui/palette_test.go` | l, p, p, TestSynthesizeOrangeDarkTheme, t, ... |
| `internal/ui/settings_form_test.go` | TestSettingsFormApplication_Submit, settings, t, form, TestSettingsFormResources_InitialState_ZeroValues, ... |
| `internal/ui/settings_test.go` | original, s, s, t, cmd, ... |
| `internal/ui/styles_test.go` | TestCenteredLine, t, rule, TestFormatValueLine, t, ... |

## Entry Points

- `internal/mouse/lexer_test.go::TestLexer`
- `internal/mouse/tracker_test.go::TestSweep_MarkerAtLineStart`
- `internal/ui/dashboard_test.go::TestFormatDuration`
- `internal/docker/application_settings_test.go::TestKeysSetVAPIDKey`
- `internal/docker/application_settings_test.go::TestKeysRegenerate`

## Connected Communities

- **docker +11 dirs · github.com/stretchr/testify/req…** (49 cross-edges)
- **ui +2 dirs · View · . · scraper** (20 cross-edges)
- **ui +2 dirs · Focused** (17 cross-edges)
- **ui +4 dirs · len** (16 cross-edges)
- **ui +4 dirs · int** (12 cross-edges)
- **ui +2 dirs · WithHelp** (11 cross-edges)
- **docker +4 dirs · Scrape** (11 cross-edges)
- **mouse** (11 cross-edges)
- **docker +1 dirs · ApplicationSettings** (9 cross-edges)
- **ui +3 dirs · Format** (8 cross-edges)
- **docker +3 dirs · restoreState** (7 cross-edges)
- **ui · renderLogoWithStarfield** (5 cross-edges)
- **ui +7 dirs · string** (4 cross-edges)
- **docker +1 dirs · generateVAPIDKeyPair** (4 cross-edges)
- **docker · Add** (4 cross-edges)
- **docker +3 dirs · TestBackupDue** (4 cross-edges)
- **ui +3 dirs · renderContent** (4 cross-edges)
- **ui · TestWithBackground** (4 cross-edges)
- **ui +1 dirs · detectFrom** (4 cross-edges)
- **metrics +2 dirs** (3 cross-edges)
- **docker +1 dirs · TestWrapPullError** (3 cross-edges)
- **docker +11 dirs · Errorf** (3 cross-edges)
- **ui · updateSettings** (3 cross-edges)
- **ui +1 dirs · View** (3 cross-edges)
- **docker · TestHostInUse** (2 cross-edges)
- **ui · keyPressMsg** (2 cross-edges)
- **docker +1 dirs · containerAppName** (2 cross-edges)
- **docker +4 dirs · uint64** (2 cross-edges)
- **docker · Update** (2 cross-edges)
- **ui · distributeWidths** (1 cross-edges)
- **docker +1 dirs · parseBackupTime** (1 cross-edges)
- **ui · environmentPressTab** (1 cross-edges)
- **docker +2 dirs** (1 cross-edges)
- **ui +1 dirs · Update · key** (1 cross-edges)
- **docker +3 dirs · demuxAndScan** (1 cross-edges)
- **ui +2 dirs · Logs** (1 cross-edges)
- **docker +1 dirs · randomID** (1 cross-edges)
- **. +1 dirs · sortApplications** (1 cross-edges)
- **ui +5 dirs** (1 cross-edges)
- **bubbles/v2 +1 dirs** (1 cross-edges)
- **ui · Update · install_app_list** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-40")
explore(operation:"context", task:"understand ui +7 dirs · github.com/stretchr/testify/ass…", format:"gcx")
relations(operation:"usages", target:{symbol:"internal/mouse/lexer_test.go::TestLexer"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
