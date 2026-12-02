# pig-autolith

Common Lisp [PiG](https://github.com/MichaelKinsy/PiG) (`v0.9.0`) Piglet that runs [Autolith](https://autolith.rocks) jobs and sessions through `autolith-bridge`.

> Independent of Lambda Symbolics and Autolith's authors; no endorsement implied. See `piglets/pig-autolith/CREDITS.md`.

## What It Ships

- **`piglets/pig-autolith`**:
  - `extensions/autolith-bridge`: Common Lisp ASDF extension providing `autolith_job`, `autolith_session`, and `/autolith`.
  - `extensions/fuse-anchor`: Empty Go factory required by PiG to produce a fused Piglet binary alongside the embedded Lisp image.
  - `piglet.yaml`: Piglet manifest targeting `linux/amd64` and `darwin/arm64` with Go and Lisp extension runtimes.
- **`scripts/install-sbcl-linux.sh`**: Checksum-pinned SBCL 2.6.9 installer for Linux x86-64 builds.

## Requirements

- PiG `v0.9.0` (`pig`) and Go `1.26+`
- SBCL `2.6.9` (to build the Lisp image or run from source)
- Autolith on `PATH` (not bundled)

## Build and Test

```bash
# Run offline Lisp bridge tests (requires SBCL and a PiG checkout)
sbcl --script piglets/pig-autolith/extensions/autolith-bridge/tests/parser-tests.lisp \
  <PiG checkout>/extensions/sdk-lisp/pig-sdk.asd

# Validate the Piglet manifest
pig piglet validate piglets/pig-autolith/piglet.yaml

# Build a fused Piglet binary with embedded Lisp image
pig piglet build piglets/pig-autolith/piglet.yaml --format binary --out ./pig-autolith
```

## License and Attribution

- Licensed under the [MIT License](LICENSE).
- Attribution and upstream notes are in `piglets/pig-autolith/CREDITS.md` and `piglets/pig-autolith/provenance.json`.
