# Ideas

> Seeds, not a backlog: what someone thought worth doing, before anyone decided to. Each one is a
> `## [YYYY-MM-DD] [seed] <title>` heading, then a few lines on why and where it came from;
> `[bug]` in place of `[seed]` marks something already broken. A seed that must wait for others
> carries an `After: "<title>", "<title>"` line. `/sdlc:status` reads the tags and that line to
> put forward what's next. `/sdlc:intent` promotes a seed into a change and tags it `[building]`;
> that change's commit deletes the entry, and history keeps it.

## [2026-11-07-1] [nit] fetch-shapefiles.sh needs the network even with a good staging copy

A cache miss downloads the release's SHA256SUMS before looking at staging, so a build with no
network fails where it used to copy from staging.

Theme: robustness
Paths: scripts/fetch-shapefiles.sh
Cost: S
Value: low
Raised by: 019-psgc-v1-0-1-manila-submuns (correctness)
