# pig-autolith Parity Matrix

## Architecture

- **Origin:** `original` (Common Lisp ASDF bridge + Go fuse anchor)
- **Version:** `0.1.0`
- **Repo:** https://github.com/Pi-in-Go/pig-autolith
- **External Runtime (not bundled):** Autolith (`https://autolith.rocks`, Lambda Symbolics, ISC; targets `v0.85.0` `cac1dc15ef9a641b908c97a39a707e37dd6460ee`: `0.68.0`–`0.85.0` scripted primary sessions without `run-job` or child roles, `0.67.47`–`0.67.66` scripted sessions plus `run-job` events, and legacy `0.67.24`–`0.67.46` detached `localgroup` sessions) + SBCL `2.6.9` (pinned SHA-256 in `scripts/install-sbcl-linux.sh`)

## Summary

| Category | Total | Ported | Host | Designed Out | Gap | In-Scope % | Actionable % | Diff | Runtime | Unit |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `build` | 1 | 1 | 0 | 0 | 0 | 100.0% | 100.0% | 0 | 0 | 1 |
| `command` | 1 | 1 | 0 | 0 | 0 | 100.0% | 100.0% | 0 | 0 | 1 |
| `tool` | 2 | 2 | 0 | 0 | 0 | 100.0% | 100.0% | 0 | 0 | 2 |
| **overall** | **4** | **4** | **0** | **0** | **0** | **100.0%** | **100.0%** | **0** | **0** | **4** |

## build

| ID | Name | Status | Proof Tier | Code | Proof / Rationale |
| --- | --- | --- | --- | --- | --- |
| `build:fuse-anchor` | Go fuse anchor with embedded SBCL Lisp image | `PORTED` | `unit-proven` | `piglets/pig-autolith/extensions/fuse-anchor/extension.go:Extension` | `piglets/pig-autolith/extensions/fuse-anchor/extension_test.go:TestFuseAnchorEmptyContract`; `piglets/pig-autolith/extensions/fuse-anchor/extension_test.go:TestBridgeArtifactsAndMissingRuntimeDiagnostics`; `.github/workflows/ci.yml` |

## command

| ID | Name | Status | Proof Tier | Code | Proof / Rationale |
| --- | --- | --- | --- | --- | --- |
| `command:autolith` | /autolith interactive command | `PORTED` | `unit-proven` | `piglets/pig-autolith/extensions/autolith-bridge/autolith-bridge.lisp:autolith` | `piglets/pig-autolith/extensions/autolith-bridge/tests/parser-tests.lisp` |

## tool

| ID | Name | Status | Proof Tier | Code | Proof / Rationale |
| --- | --- | --- | --- | --- | --- |
| `tool:autolith_job` | autolith_job Common Lisp bridge tool | `PORTED` | `unit-proven` | `piglets/pig-autolith/extensions/autolith-bridge/autolith-bridge.lisp:run-autolith-job` | `piglets/pig-autolith/extensions/autolith-bridge/tests/parser-tests.lisp` |
| `tool:autolith_session` | autolith_session Common Lisp bridge tool | `PORTED` | `unit-proven` | `piglets/pig-autolith/extensions/autolith-bridge/autolith-bridge.lisp:run-autolith-session` | `piglets/pig-autolith/extensions/autolith-bridge/tests/parser-tests.lisp` |
