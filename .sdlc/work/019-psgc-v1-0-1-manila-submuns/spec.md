---
id: 019
slug: psgc-v1-0-1-manila-submuns
kind: spec
created: 2026-11-07
updated: 2026-11-07
---

# 019 — Build 2026-3q from PSGC shapefiles v1.0.1 (Manila sub-municipality shapes) · spec

> Tier 2 only. Reads from intent.md; read by plan.md. If you can't write a testable requirement
> list, the intent isn't understood yet — go back to Stage 1 rather than designing around the fog.

## Requirements

1. **R1. Fetch is anchored to the tag.** `fetch-shapefiles.sh TAG QUARTER` reuses a cached
   `scripts/processed/<quarter>/` only when the tag it was fetched from (recorded as
   `scripts/processed/<quarter>/TAG`) equals `TAG` and its files verify; otherwise it fetches
   again. Check: with a v1.0.0 cache, running it for `v1.0.1` refetches, and
   `PH_Adm4_BgySubMuns.shp.zip` then matches v1.0.1's `SHA256SUMS` line (`0c162703…`).
2. **R2. Staging is anchored to the release (nit 2026-10-25-2).** A `release-staging/<quarter>/`
   copy is used only when its `SHA256SUMS` is byte-identical to release `TAG`'s `SHA256SUMS`,
   downloaded from GitHub; otherwise the files are downloaded from the release. Check: with
   `PSGC_STAGING` pointing at a copy whose `SHA256SUMS` differs from the release's, it prints
   `downloaded from release`, not `copied from staging`.
3. **R3. No git error outside a checkout (nit 2026-10-25-1).** Where `git rev-parse` fails,
   `fetch-shapefiles.sh` prints no `fatal:` and resolves staging relative to the repo root, not the
   cwd. Check: run from a copy without `.git`, stderr has no `fatal`.
4. **R4. Built from v1.0.1.** `latest/manifest.json` has `source.tag: "v1.0.1"`,
   `psgc: "2026-3q"`, and `version` still `1.1.0` (`/sdlc:release` bumps it, not this change).
5. **R5. Manila gets its sub-municipalities.** Each of the four committed Manila files
   (`latest/{geojson,topojson}/municities/{medres,lowres}/bgysubmuns-municity-1380600000*`), and the
   two hires files in `2026-3q/`, holds the features `1380601000`, `1380602000`, … `1380614000` and
   no other `SubMun`: each with non-null geometry, `geo_level: "SubMun"`, `geom_src: "dissolved"`,
   `adm3_psgc: 1380600000`.
6. **R6. Manila keeps everything else.** Each of those files still has 897 `geo_level == "Bgy"`
   features with non-null geometry, plus `1303901906` and `1303901907`: 913 features in all.
7. **R7. Nothing else changes.** `git diff --stat master -- latest/` lists exactly 5 files: the 4
   Manila files and `latest/manifest.json`. No path is added, removed or renamed.
8. **R8. The release refuses a mismatched build.** `release-assets.sh` refuses when
   `<quarter>/build.json`'s `tag` differs from `latest/manifest.json`'s `source.tag`. Check: a
   v1.0.0 `build.json` against a v1.0.1 manifest exits non-zero and names both tags.
9. **R9. Docs say how to tell the levels apart.** The README's `geom_src` bullet says Manila's
   sub-municipalities are `dissolved` from their barangays and overlap them in Manila's file; to
   colour or total by barangay keep `geo_level == "Bgy"`; a barangay's sub-municipality is its
   code with the last three digits zeroed. The comment at `scripts/topojson-municities.sh:40` no
   longer names Manila: its `none` rows are now four barangays (in `1206317000`, `1903617000`).
10. **R10. The gate passes**, and `sdlc.py check --strict` does.

## Design

**Fetch (R1–R3), `scripts/fetch-shapefiles.sh`.** The release's `SHA256SUMS` for `TAG` becomes
the anchor. Cache hit: the recorded `$DEST/TAG` must equal the argument before `verified` is
consulted. Miss: download the release's `SHA256SUMS` (one small file) first; staging is usable
only if its `SHA256SUMS` `cmp`s identical to it and `verified` passes; otherwise download the
rest. The existing `verified` then runs on the result, and success writes `$DEST/TAG`. The
`meta.json` publication check on staging can stay as a cheap first test; the release-checksum
match is the stronger one. `MAIN` comes from `git … rev-parse … 2>/dev/null`, falling back to
`$ROOT` when it fails.

Why it matters: the main checkout's `scripts/processed/2026-3q/` holds v1.0.0 today
(`PH_Adm4_BgySubMuns.shp.zip` `96bfad32…`). `build-quarter.sh v1.0.1 2026-3q` run there would
print "verified, nothing fetched" and write a `build.json` saying v1.0.1, a silent mislabel. R1
is what stops it. Upstream's `../philippines-psgc-shapefiles/release-staging/2026-3q/` already
matches v1.0.1, so the build can copy from it.

**What changed upstream, measured.** Of the 42,026 rows of v1.0.1's `PH_Adm4_BgySubMuns.csv`,
exactly 14 differ from v1.0.0's: `1380601000`…`1380614000`, now `geo_level SubMun`,
`geom_src dissolved`. No row is added or removed. The remaining four `geom_src = 'none'` rows are
barangays (`1206317017`, `1903617146`–`1903617148`) and stay out.

**Build.** `scripts/build-quarter.sh v1.0.1 2026-3q`, then `scripts/publish-latest.sh 2026-3q`,
every level. Levels 0–3 are byte-identical in v1.0.1, but the whole-quarter build is what
`publish-latest.sh` (file counts) and `release-assets.sh` (diffs every level against `latest/`)
both assume; a municities-only path would be a second way to build, used once. The municities
script needs no logic change: the `geom_src <> 'none'` filter now passes the 14 and still drops
the four shapeless barangays. Manila's barangays are re-simplified at medres and lowres alongside
the 14 new shapes, as AGENTS.md describes; expected, and inside Manila's files.

**Same file, overlapping.** The sub-municipalities go in `bgysubmuns-municity-1380600000` beside
their barangays: the name already says `bgysubmuns`, the README already promises "barangays and
sub-municipalities", and it adds no path. Manila's barangay codes nest under them by prefix (259
under `1380601000` … 99 under `1380614000`, 897 in all). The overlap is documented (R9), not
designed away.

**Release (R8).** One check in `release-assets.sh`. The build directory must be this change's,
in the checkout that releases or via `BUILD_ROOT`; the main checkout's `2026-3q/` is the v1.0.0
build, which R8 and the existing diff both refuse.

## Contracts touched

- **Paths are public API.** No name changes, since no code changes; R7 proves it. Four hotlinked
  files change content; the release notes say so.
- **Vintages are releases.** v1.0.0 and v1.1.0 (both 2026-3q) are untouched; the next
  `/sdlc:release` adds a third 2026-3q release, which is already normal here.
  `release-publish.sh` still refuses an existing tag.
- **The PSGC hierarchy holds.** Each sub-municipality's parent is Manila (`adm3_psgc
  1380600000`), in Manila's file and no other (R5, R7); its id is its own PSGC code.
- **Output location and form.** Only `latest/` medres and lowres are committed (the gate);
  `keep-shapes` unchanged, and R5/R6 check nothing goes null.

No invariant changes.

## Alternatives rejected

- **A separate file of Manila's sub-municipalities** (`submuns-municity-1380600000`): a new path
  and a new naming pattern for one city, when the existing name and README already cover them.
- **Filtering `geo_level == "SubMun"` out to keep the file overlap-free:** leaves the 14 PSGC
  codes out of the dataset, which is the problem.
- **A `submun_psgc` property on Manila's barangays:** upstream doesn't carry it, the code's prefix
  gives it (R9 documents that), and it'd be a schema addition for 897 features in one file.
- **Rebuilding municities only:** see Design; a second build path, and the release check diffs
  every level anyway.
- **Deleting the main checkout's cache by hand instead of R1:** works until the next same-quarter
  correction.

## Verification

Machine prerequisite, not a repo change: GDAL currently fails to load `libsimdjson.34.dylib`;
`brew upgrade` (or `brew reinstall simdjson apache-arrow gdal`) until `ogrinfo --version` runs.

```bash
scripts/build-quarter.sh v1.0.1 2026-3q && scripts/publish-latest.sh 2026-3q
jq -r .tag 2026-3q/build.json                                    # v1.0.1
git diff --stat master -- latest/ | tail -1                      # 5 files changed
for f in latest/*/municities/*/bgysubmuns-municity-1380600000* 2026-3q/*/municities/hires/bgysubmuns-municity-1380600000*; do
  jq -c '(.features // [.objects[].geometries[]]) | map(.properties)
    | {n: length, sub: (map(select(.geo_level=="SubMun").adm4_psgc)|sort),
       bgy: (map(select(.geo_level=="Bgy"))|length)}' "$f"
done   # each: n 913, sub = 1380601000…1380614000, bgy 897
jq '[.features[]|select(.geometry==null)]|length' latest/geojson/municities/*/bgysubmuns-municity-1380600000*   # 0, 0
```

Plus, recorded in `checks.md`: the R1–R3 fetch checks (old-tag cache, mismatched staging copy, a
run outside a checkout), R8 against a hand-edited `build.json` in the scratchpad, and the gate.

**Stop if R7 shows more than 5 files:** the tools (GDAL/mapshaper, upgraded since 2026-10-25)
now write other output too, and that's the human's decision, not something to commit.
