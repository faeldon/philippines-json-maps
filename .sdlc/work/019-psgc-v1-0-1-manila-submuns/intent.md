---
id: 019
slug: psgc-v1-0-1-manila-submuns
tier: 2
impact: minor
stage: shipped
created: 2026-11-07
updated: 2026-11-07
shipped: 2026-11-07
idea:
depends_on:
serves: [O1, O2]
---

# 019 — Build 2026-3q from PSGC shapefiles v1.0.1 (Manila sub-municipality shapes)

> Stage 1: why this change is worth making, in its originator's words. Read by `/sdlc:spec` at
> Tier 2, or by plan mode at Tier 1; `/sdlc:status` counts the open questions not yet struck.

## Problem

`latest/` is built from `faeldon/philippines-psgc-shapefiles` **v1.0.0** (`latest/manifest.json`:
`"tag": "v1.0.0"`). In that release Manila's 14 sub-municipalities (`1380601000` Tondo I/II to
`1380614000` Santa Ana) have no shape (`geom_src = 'none'`, length and area 0), so
`scripts/topojson-municities.sh:41` filters them out (`geom_src <> 'none'`). Manila's
`latest/*/municities/*/bgysubmuns-municity-1380600000.*` holds its 897 barangays plus 2 other areas
(e.g. `1303901906` Manila North Cemetery, `geo_level` null), but **none of the 14
sub-municipalities**: someone mapping Manila by district can't find Tondo or Sampaloc under their
PSGC codes in their parent's file.

Upstream **v1.0.1** (published 2026-11-07, same PSGC quarter 2026-3q, upstream issue #1) fixes
that: each sub-municipality is now the union of its barangays, `geom_src = 'dissolved'`, with
length and area measured from that union, in both `PH_Adm4_BgySubMuns` and `_complete`. No other
row changes, and there are no PSGC updates.

## Outcome

- `latest/manifest.json` records source tag `v1.0.1`, still `psgc: 2026-3q`.
- Manila's `bgysubmuns-municity-1380600000` file, at every resolution and in both GeoJSON and
  TopoJSON, has features `1380601000`…`1380614000`, each with a non-null geometry,
  `adm3_psgc = 1380600000` and `geom_src = "dissolved"`; its 897 barangays are still there.
- No other file under `latest/` changes: a diff of `latest/` before and after the rebuild touches
  only Manila's files.
- The 2026-3q build from v1.0.1, hires included, is a new GitHub release of this repo; the release
  published from v1.0.0 stays as it is.
- **Moves O1:** `latest/` matches the newest shapefile release for the current PSGC quarter, one
  day after it was published.
- **Moves O2:** Manila's sub-municipalities are found in exactly their parent's file under their
  own PSGC codes, with no data-error report needed to get them there.

## Affected

- **Area:** the municities level (barangays and sub-municipalities per municipality or city), and
  the build/publish pipeline that records the source tag.
- **Files & components:** `scripts/topojson-municities.sh` (the `geom_src` filter and its
  comment); `scripts/fetch-shapefiles.sh` (its cache and staging aren't keyed by tag);
  `scripts/release-assets.sh`; `README.md`; `latest/{geojson,topojson}/municities/{medres,lowres}/bgysubmuns-municity-1380600000*`;
  `latest/manifest.json`; possibly `AGENTS.md` (which describes `geom_src = 'none'` rows as left
  out) and the release scripts, if a second release of the same quarter trips them.
- **Downstream:** anyone hotlinking Manila's file at `raw.githubusercontent.com/.../master/latest/...`,
  live the moment `master` is pushed. A choropleth keyed on `adm4_psgc` that sums or colours every
  feature would now draw 14 polygons over the barangays they're made of. Release-asset users get a
  new release, not changed old ones.
- **Contracts:** *Paths are public API* (no file name should change: no PSGC code changes);
  *Vintages are releases* (the existing 2026-3q assets are never replaced); *The PSGC hierarchy
  holds* (the sub-municipalities' parent is Manila, `1380600000`); `keep-shapes` on every
  `-simplify`.

## Constraints

- No path under `latest/` is renamed, added or removed beyond what the spec decides for Manila.
- The published release built from v1.0.0 is not touched, re-uploaded or re-tagged.
- Only Manila's files change. Adding 14 features reshapes Manila's barangays at medres and lowres
  (`-simplify N%` is per file); that is expected, but it must stay inside that one file.
- `keep-shapes` stays on every `-simplify`; neither the 14 dissolved shapes nor the barangays
  collapse to `geometry: null`.
- Hires stays out of the tree.

## Open questions

- ~~Same file as Manila's barangays, overlapping them (upstream's advice: keep `geo_level == "Bgy"`
  to total an area), or somewhere else, such as a file of Manila's sub-municipalities (a new
  path)?~~ Resolved: same file, `bgysubmuns-municity-1380600000`; its name and the README already
  cover sub-municipalities, and no path is added
- ~~What does a consumer filter on to tell them apart (`geo_level` `SubMun` vs `Bgy`,
  `geom_src`), and is that worth saying in the README?~~ Resolved: `geo_level`, said in the
  README's `geom_src` bullet (spec R9)
- ~~Rebuild every level or only municities? Only Level 4 changed upstream, but `build-quarter.sh`
  and `release-assets.sh` assume a whole-quarter build directory.~~ Resolved: every level, with
  `build-quarter.sh`; levels 0–3 should come out byte-identical (spec R7)
- ~~How do two releases of one PSGC quarter coexist: the release's name, its notes ("data
  correction, not a PSGC update"), whether `release-assets.sh` or `renamed-paths.sh` assume one
  release per quarter, and whether the bump is a patch (1.1.1) or minor (1.2.0)?~~ Resolved:
  already normal (v1.0.0 and v1.1.0 are both 2026-3q, named by version tag); patch vs minor is
  `/sdlc:release`'s call
- ~~Should a sub-municipality's barangays carry its code as an extra ancestor property? (Today
  they carry `adm1`–`adm3` only.)~~ Resolved: not added; a barangay's sub-municipality is its code
  with the last three digits zeroed, documented in the README
