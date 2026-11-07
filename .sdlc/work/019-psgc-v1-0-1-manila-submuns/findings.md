# Findings

> What `/sdlc:ship`'s review found, one `## ` section a finding, written after every review and
> committed with the change. A rerun keeps each id, marks one the diff no longer shows `fixed`,
> and never raises again one answered `wrong`, `intentional` or `minor`. `sdlc.py` reads each
> heading and its `Evidence:`, `Class:`, `Disposition:` and `Reason:` lines, and `By: fresh` on a
> finding the fresh-context reviewer raised, counts them into the `Sdlc-Findings` trailer, and
> `ship` refuses while one is still `open`.

## F1. [nit] [correctness] A cache miss now needs the network even when staging is good

The release's `SHA256SUMS` is fetched before staging is considered, so a build with no network
and a valid staging copy now fails with curl's error where it used to copy from staging. The
anchor needs the release's sums; an offline fallback would need them recorded somewhere else.

Evidence: scripts/fetch-shapefiles.sh:47
Class: a new hard dependency on an outside service at an existing entry point; nowhere else here
Disposition: recorded

## F2. [nit] [correctness] release-assets.sh reports a missing build.json as a jq error

A build directory without `build.json` (a `build-quarter.sh` that failed before its last step)
now stops at `jq: error: Could not open file …/build.json` rather than a refusal naming the fix.

Evidence: scripts/release-assets.sh:18
Class: an unguarded read of a file the script assumes exists; publish-latest.sh checks it first
Disposition: minor
Reason: the build that lacks it didn't finish, jq's message names the file, and it still refuses
