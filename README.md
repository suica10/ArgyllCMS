# ArgyllCMS — Spyder 2024 Fix Fork

An unofficial GitHub import of ArgyllCMS V3.5.0, with one fix on top:
**the Datacolor Spyder 2024 calibration-table overflow is fixed**, so the
OLED and Mini-LED measurement modes work.

ArgyllCMS itself is Graeme Gill's ICC colour management system — display,
printer, scanner and camera profiling, driven from the command line and
used as the engine behind tools such as
[NoBeggingCal](https://github.com/suica10/NoBeggingCal) / DisplayCAL.
Upstream has no official GitHub repository, so this repo starts from the
official V3.5.0 source release published at
[argyllcms.com](https://www.argyllcms.com/).

**Latest patched build: `v3.5.1-nbc.1`** — see
[Releases](https://github.com/suica10/ArgyllCMS/releases).

## The Spyder 2024 fix

In upstream V3.5.0 (and earlier), the Spyder X2 driver sizes its
calibration table for the X2's five display types — but the Spyder 2024
has seven:

| Index | Display type |
|---|---|
| 0–4 | The five types shared with the Spyder X2 |
| 5 | **OLED** |
| 6 | **Mini-LED** |

Selecting OLED or Mini-LED indexed past the end of the table:

- **OLED** — the measurement-setup gain value was corrupted, and every
  measurement failed with a checksum error.
- **Mini-LED** — the write went past the end of the driver object, so
  results could not be trusted.

The fix is one line in `spectro/spydX2.h`: the `cinfo` array grows from
`SPYDX2_NOCALIBS` (5) to `SPYD2024_NOCALIBS` (7) elements. The Spyder X2
only ever uses indices 0–4, so its behaviour is unchanged. Full details
are in `PATCH-NOTES.txt` on the fix branch.

### Why the patched build reports version 3.5.1

DisplayCAL / NoBeggingCal unlock the Spyder 2024 OLED and Mini-LED modes
only when ArgyllCMS reports a version newer than 3.5.0. The patched
build therefore identifies itself as **3.5.1** (`ARGYLL_VERSION 0x03051`)
— that is this fork's build number, not an upstream release. An earlier
release, `v3.5.0-nbc.1`, carries the same fix and keeps reporting 3.5.0.

Note: the first run of a patched build ignores any black-calibration
cache (`.spydX2_<serial>.cal`) written by unpatched 3.5.0 and recreates
it, because the driver structure size changed.

## Downloads

Prebuilt Windows x64 binaries are attached to each release:

- **`v3.5.1-nbc.1`** (recommended) — the fix, reporting version 3.5.1 so
  DisplayCAL unlocks the OLED / Mini-LED modes through its normal check.
- **`v3.5.0-nbc.1`** — the same fix, reporting version 3.5.0.

## Repository layout

- `main` — the pristine upstream V3.5.0 import (tag `v3.5.0-upstream`,
  commit `03df853`), plus this README.
- `fix/spyder2024-cinfo-overflow` — the fix, the version bump,
  `PATCH-NOTES.txt`, and the Windows x64 build workflow
  (`.github/workflows/build-win64.yml`, Jam build).
- The upstream `ReadMe.txt` and documentation in `doc/` are Graeme
  Gill's, unchanged.

## Credits

- **ArgyllCMS** — created and maintained by Graeme Gill. All of the
  actual colour work is his; this fork changes one array size and a
  version number.
- The Spyder 2024 fix was prepared for use with
  [NoBeggingCal](https://github.com/suica10/NoBeggingCal).

## License

AGPL-3.0, as upstream. See `License.txt`.

---

日本語版: [README.ja.md](README.ja.md)
