---
id: 019
slug: psgc-v1-0-1-manila-submuns
kind: plan
created: 2026-11-07
updated: 2026-11-07
---

# 019 — Build 2026-3q from PSGC shapefiles v1.0.1 (Manila sub-municipality shapes) · plan

## Context

Upstream `faeldon/philippines-psgc-shapefiles` v1.0.1 (same quarter, 2026-3q) gives Manila's 14
sub-municipalities (`1380601000`…`1380614000`) dissolved shapes; `latest/` is built from v1.0.0
and leaves them out (`geom_src = 'none'`). Spec `.sdlc/work/019-psgc-v1-0-1-manila-submuns/spec.md`
(R1–R10): anchor the fetch to the source tag (the main checkout's cache holds v1.0.0 and would be
reused silently), rebuild 2026-3q from v1.0.1, publish to `latest/`, guard the release against a
mismatched build, and document the overlap. GDAL works again after `brew upgrade` (3.13.3,
mapshaper 0.7.98).

## Files to change

- `scripts/fetch-shapefiles.sh` — tag-anchored cache and staging; no `fatal:` outside a checkout (R1–R3).
- `scripts/release-assets.sh` — refuse when `<quarter>/build.json` `.tag` ≠ manifest `.source.tag` (R8).
- `scripts/topojson-municities.sh` — comment at line 40 only: the `none` rows are now four barangays (R9).
- `README.md` — `geom_src` bullet (line 76): sub-municipalities dissolved, overlap, `geo_level == "Bgy"`, code prefix (R9).
- `latest/{geojson,topojson}/municities/{medres,lowres}/bgysubmuns-municity-1380600000*` — regenerated (R5, R6).
- `latest/manifest.json` — `source.tag` → `v1.0.1`, `built` → today (R4).
- `.sdlc/work/019-…/checks.md` (new, at Stage 4) — the outputs below.

AGENTS.md needs no edit (line 84 still true: `none` rows are left out).

## Work order

1. **fetch-shapefiles.sh** (R1–R3), all in the existing style:
   - `MAIN="$(dirname "$(git -C "$ROOT" rev-parse --path-format=absolute --git-common-dir 2>/dev/null)")"`
     guarded: if `git` fails, `MAIN=$ROOT` (R3).
   - Cache hit requires `[ "$(cat "$DEST/TAG" 2>/dev/null)" = "$TAG" ] && verified "$DEST"` (R1).
   - On a miss: `curl` the release's `SHA256SUMS` to a temp file (`mktemp`, trap-removed) first.
     Staging is used only when `meta.json` publication matches, `cmp -s "$STAGING/SHA256SUMS" "$tmp"`,
     and `verified "$STAGING"` (R2). Otherwise download the files, using the fetched `SHA256SUMS`
     (move it into `$DEST`, don't download it twice).
   - After the existing final `verified "$DEST"` succeeds, `echo "$TAG" > "$DEST/TAG"`.
   - Stop and test R1–R3 (Tests) before building.
2. **release-assets.sh** (R8): after the `[ -d "$BUILD" ]` line, compare
   `jq -r .tag "$BUILD/build.json"` with `$SRC_TAG`; refuse naming both. Test R8.
3. **Build in this worktree**: `scripts/build-quarter.sh v1.0.1 2026-3q` (staging copy, so no
   700 MB download; municities is the long one). Check `2026-3q/build.json` tag and the hires Manila
   files (R5, R6) before publishing.
4. **Publish**: `scripts/publish-latest.sh 2026-3q`. Check R7: `git diff --stat -- latest/` must
   be exactly 5 files. **If more, stop and ask** — tool output drift, not something to commit.
5. **Docs** (R9): municities comment; README `geom_src` bullet.
6. **Gate + `sdlc.py check --strict`** (R10); record everything in `checks.md`.

Not in this change: `scripts/sample-maps.sh` (README images are country/region level, unaffected).

## Tests

All manual (the repo has no test suite); each recorded in `checks.md`.

- **R1:** seed `scripts/processed/2026-3q/` by copying the main checkout's v1.0.0 cache (with
  `echo v1.0.0 > TAG`), run `scripts/fetch-shapefiles.sh v1.0.1 2026-3q`: it must not say
  "nothing fetched", and afterwards `grep PH_Adm4_BgySubMuns.shp.zip SHA256SUMS` = `0c162703…`,
  `cat TAG` = `v1.0.1`. Rerun: "verified, nothing fetched".
- **R2:** `PSGC_STAGING=<scratchpad copy of staging with v1.0.0's SHA256SUMS>` and an emptied
  cache → prints "downloaded from release" (can be interrupted after the message once the
  `SHA256SUMS` mismatch path is shown, or let it finish). Real staging → "copied from staging".
- **R3:** copy `scripts/` to a scratchpad dir without `.git`, run it with `PSGC_STAGING` set,
  `2>&1 | grep -c fatal` = 0.
- **R4:** `jq '{version, psgc, tag: .source.tag}' latest/manifest.json` → `1.1.0`, `2026-3q`, `v1.0.1`.
- **R5/R6:** the jq loop from the spec's Verification over the 4 `latest/` and 2 hires Manila
  files: `n 913`, `sub` = the 14 codes, `bgy 897`; null-geometry count 0.
- **R7:** `git diff --stat -- latest/ | tail -1` → `5 files changed`; `git status --short latest/`
  shows no `??` or `D`.
- **R8:** in the scratchpad, `BUILD_ROOT=<dir>` holding a copy of `2026-3q/` whose `build.json`
  says `v1.0.0` → `release-assets.sh vtest` exits non-zero naming `v1.0.0` and `v1.0.1`; nothing
  written to `dist/vtest` (delete it if created).
- **R9:** read the diff of README and the comment.
- **R10:** the gate from `commands.check`, and `sdlc.py check --strict`.

## Rollback

`git revert <sha>` restores the scripts, docs, the 4 Manila files and the manifest. Not covered:

- the worktree's `2026-3q/` build and `scripts/processed/2026-3q/` (gitignored): `rm -rf` them, or
  leave them.
- after a push to `master`, hotlinkers have already fetched the new Manila files; the revert is
  itself a push.
- a GitHub release cut from it is immutable; a revert needs a further release, never a replacement.

**Release note for `/sdlc:release`:** the main checkout's `2026-3q/` is the v1.0.0 build, so
`release-assets.sh` there will (correctly) refuse. Release with `BUILD_ROOT=<this worktree>`
before `/sdlc:close` removes the worktree, or rebuild in the main checkout (R1 makes its cache
refetch v1.0.1).
