# Checks

> The change's acceptance checks: each `## ` section is one, which only a deliberate revert could
> fail, so it stays out of the suite. `/sdlc:ship` reruns every one from the checkout root before
> it commits, and a check passes when its one `sh` block exits 0 and leaves the working tree as it
> found it. `sdlc.py` reads each section's name and that block, nothing else.
>
> Run once by hand on 2026-11-07, not rerunnable here (each needs the 700 MB shapefiles):
> R1, a v1.0.0 cache tagged `v1.0.0`, then `fetch-shapefiles.sh v1.0.1 2026-3q`, copied from
> staging, left `PH_Adm4_BgySubMuns.shp.zip` `0c162703…` and `TAG` `v1.0.1`; rerun said "v1.0.1
> verified … nothing fetched"; an untagged cache refetched. R2, staging holding v1.0.0's files and
> `SHA256SUMS` (self-consistent) printed "downloaded from release v1.0.1". R3, the scripts copied
> outside any checkout, run from `/`: no `fatal`, staging found at `<root>/../philippines-psgc-shapefiles`.
> Build: `build-quarter.sh v1.0.1 2026-3q` exit 0, hires Manila files 913 features, 14 SubMun;
> `release-assets.sh` on the real build exit 0, notes "0 removed, 0 added" at every level.

## Manifest records v1.0.1, quarter and version unchanged (R4)

Only reverting the publish brings back `v1.0.0`.

```sh
test "$(jq -c '[.version, .psgc, .source.tag]' latest/manifest.json)" = '["1.1.0","2026-3q","v1.0.1"]'
```

## Manila's files hold its 14 sub-municipalities and all its barangays (R5, R6)

Each of the four committed files: 913 features, exactly `1380601000`…`1380614000` as `SubMun`,
`dissolved`, under `adm3_psgc` 1380600000, 897 `Bgy`, and no null geometry.

```sh
for f in latest/geojson/municities/*/bgysubmuns-municity-1380600000.*.json latest/topojson/municities/*/bgysubmuns-municity-1380600000.topo.*.json; do
  jq -e '(.features // [.objects[].geometries[]]) as $fs | ($fs | map(.properties)) as $p
    | ($fs | length) == 913
    and ($p | map(select(.geo_level == "SubMun" and .geom_src == "dissolved" and .adm3_psgc == 1380600000) | .adm4_psgc) | sort)
        == [range(1; 15) | 1380600000 + . * 1000]
    and ($p | map(select(.geo_level == "SubMun")) | length) == 14
    and ($p | map(select(.geo_level == "Bgy")) | length) == 897
    and ($fs | map(select((.geometry // .type) == null)) | length) == 0' "$f" >/dev/null || { echo "fail: $f"; exit 1; }
done
test "$(ls latest/*/municities/*/bgysubmuns-municity-1380600000* | wc -l | tr -d ' ')" = 4
```

## Only Manila's four files and the manifest changed under latest/ since v1.1.0 (R7)

No path added, removed or renamed; no other file's content changed.

```sh
test "$(git diff --name-status v1.1.0 -- latest/ | sort)" = "$(printf '%s\n' \
  'M	latest/geojson/municities/lowres/bgysubmuns-municity-1380600000.0.001.json' \
  'M	latest/geojson/municities/medres/bgysubmuns-municity-1380600000.0.01.json' \
  'M	latest/manifest.json' \
  'M	latest/topojson/municities/lowres/bgysubmuns-municity-1380600000.topo.0.001.json' \
  'M	latest/topojson/municities/medres/bgysubmuns-municity-1380600000.topo.0.01.json' | sort)"
```

## release-assets.sh refuses a build from another source tag (R8)

A build directory whose `build.json` says `v1.0.0` against `latest/`'s `v1.0.1` exits non-zero,
naming both, before it writes `dist/`.

```sh
d=$(mktemp -d) && mkdir "$d/2026-3q" && echo '{"tag":"v1.0.0"}' > "$d/2026-3q/build.json"
out=$(BUILD_ROOT="$d" scripts/release-assets.sh vcheck019 2>&1) && { rm -rf "$d"; exit 1; }
rm -rf "$d"
echo "$out" | grep -q 'built from v1.0.0, latest/ from v1.0.1' && test ! -e dist/vcheck019
```

## fetch-shapefiles.sh keys its cache by tag and staging by the release's SHA256SUMS (R1–R3)

Static: the run-once results are in the header; this guards the three conditions in the script.

```sh
grep -q 'cat "$DEST/TAG" 2>/dev/null)" = "$TAG" ] && verified "$DEST"' scripts/fetch-shapefiles.sh \
  && grep -q 'cmp -s "$STAGING/SHA256SUMS" "$SUMS"' scripts/fetch-shapefiles.sh \
  && grep -q 'echo "$TAG" > "$DEST/TAG"' scripts/fetch-shapefiles.sh \
  && grep -q -- '--git-common-dir 2>/dev/null)"; then' scripts/fetch-shapefiles.sh
```

## README says how to tell sub-municipalities from barangays (R9)

```sh
grep -q 'keep `geo_level == "Bgy"`' README.md && grep -q '1380601001` → `1380601000' README.md \
  && ! grep -q "Manila's sub-municipalities" scripts/topojson-municities.sh
```
