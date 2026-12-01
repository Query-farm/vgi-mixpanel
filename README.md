<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Mixpanel Events, Funnels, Retention and User Profiles in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-mixpanel/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-mixpanel/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-mixpanel/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-mixpanel?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/mixpanel/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-mixpanel</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Mixpanel product analytics as SQL, read-only: raw events streamed from the
[Raw Event Export API](https://docs.mixpanel.com/reference/raw-event-export), segmentation,
funnel and retention reports from the [Query API](https://docs.mixpanel.com/reference/query-api),
user profiles and cohorts, the Lexicon data dictionary and annotations. A `unified` schema
repeats events, users, cohorts and definitions in the column names shared with the Amplitude
and PostHog workers.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/mixpanel/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'mixpanel' AS mixpanel (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-mixpanel'
);

-- The events() result columns (binds only; attach a mixpanel secret and
-- drop LIMIT 0 for rows)
SELECT event_name, event_time, distinct_id, os, properties
FROM mixpanel.main.events()
LIMIT 0;

-- The segmentation() result columns (binds only; attach a mixpanel secret
-- and drop LIMIT 0 for rows)
SELECT event, segment, period_start, value
FROM mixpanel.main.segmentation('Sign Up', '2026-11-01', '2026-11-03')
LIMIT 0;

-- Revenue per user from Purchase events
SELECT distinct_id, count(*) AS purchases,
  sum((properties->>'revenue')::DOUBLE) AS revenue
FROM mixpanel.main.events(
  from_date := '2026-11-01',
  to_date := '2026-11-03'
)
WHERE event_name = 'Purchase'
GROUP BY distinct_id
ORDER BY revenue DESC;
```

## Documentation

- **[Orchard: Query Mixpanel Events, Funnels, Retention and User Profiles](https://query.farm/products/orchard/connectors/mixpanel/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/mixpanel/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (expressions, export window/resume, report shapes, auth)
make test-sql                  # test/sql/mixpanel.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
