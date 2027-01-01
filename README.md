<p align="center">
  <img src="https://raw.githubusercontent.com/Pi-in-Go/pig-autolith/main/assets/card.webp" alt="pig-autolith — PiG Piglet" width="100%">
</p>

<h1 align="center">pig-autolith</h1>

<p align="center">
  Common Lisp PiG Piglet bridging PiG to Autolith jobs and sessions.
</p>

<p align="center">
  <a href="https://github.com/Pi-in-Go/pig-autolith/actions/workflows/ci.yml"><img src="https://github.com/Pi-in-Go/pig-autolith/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <img src="https://img.shields.io/badge/Go-1.26+-00ADD8" alt="Go: 1.26+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="License: MIT"></a>
  <br>
  <a href="https://autolith.rocks"><img src="https://img.shields.io/badge/Autolith-autolith.rocks-8A2BE2" alt="Autolith: autolith.rocks"></a>
  <a href="https://pi-in-go.dev"><img src="https://img.shields.io/badge/PiG-pi--in--go.dev-25c99b" alt="PiG: pi-in-go.dev"></a>
</p>

---

`pig-autolith` packages a Common Lisp ASDF extension (`autolith-bridge`) with a fused [PiG](https://github.com/Pi-in-Go/PiG) binary to run [Autolith](https://autolith.rocks) jobs and sessions.

## Requirements

- PiG (`pig`) and Go 1.26+
- SBCL 2.6.9 (to build the embedded Lisp image or run from source)
- `autolith` on `PATH` (not bundled)

## Build and run

```sh
pig piglet validate piglets/pig-autolith/piglet.yaml
pig piglet build piglets/pig-autolith/piglet.yaml --format binary --out ./pig-autolith
./pig-autolith
```

## What is included

| Path | Role |
| --- | --- |
| `piglets/pig-autolith/extensions/autolith-bridge` | Common Lisp extension providing `autolith_job`, `autolith_session`, and `/autolith` |
| `piglets/pig-autolith/extensions/fuse-anchor` | Go fuse anchor required to build a fused binary with the embedded Lisp image |
| `piglets/pig-autolith/piglet.yaml` | Piglet manifest targeting `linux/amd64` and `darwin/arm64` |
| `scripts/install-sbcl-linux.sh` | Checksum-pinned SBCL 2.6.9 installer for Linux x86-64 builds |

## Test

```sh
sbcl --script piglets/pig-autolith/extensions/autolith-bridge/tests/parser-tests.lisp \
  <PiG checkout>/extensions/sdk-lisp/pig-sdk.asd
```

## Upstream and license

Independent of Lambda Symbolics and Autolith's authors; no endorsement implied. Licensed under [MIT](LICENSE); see [`piglets/pig-autolith/CREDITS.md`](piglets/pig-autolith/CREDITS.md) and [`piglets/pig-autolith/provenance.json`](piglets/pig-autolith/provenance.json).
