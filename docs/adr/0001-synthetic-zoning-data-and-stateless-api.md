# ADR-001: Synthetic Zoning Data and Stateless API

**Status:** Accepted 
**Date:** 2026-12-06

## Context

F0 delivers the geospatial validation core. Two decisions shape its scope: the data source for zoning, and how much state the API carries. Both affect how fast F0 finishes and how cleanly the core reuses in the AWS pipeline (F3).

## Decision

1. **Synthetic zoning data.** 4–5 adjacent, non-overlapping polygons drawn manually in a ~2 km × 2 km area, stored in `data/zones.geojson`, loaded idempotently by a seed script.
2. **Stateless API.** The FastAPI service only validates a geometry on demand. No `applications` table, no status tracking, no request persistence.

## Alternatives considered

- **Real OSM data.** More realistic, but requires cleaning (tags, topology, licensing) and produces non-deterministic test answers. Cleaning effort has no portfolio value.
- **Full permit-management API from F0.** Would include an `applications` table and status tracking. Makes F0 larger, duplicates state that F3 introduces properly with DynamoDB and Step Functions, and blurs the boundary of the reusable core.

## Consequences

- Tests are fast, deterministic, and have known correct answers.
- F0 stays small and unblocks F1 and the AWS phases quickly.
- The geospatial core is a pure module with no HTTP or state dependencies, so it can be reused verbatim inside the F3 Lambda container.
- The synthetic zones do not exercise real-world edge cases (slivers, multipolygons with holes, CRS mismatches). These must be added manually if needed.
- The F0 demo is a single endpoint; the README must lead with the AWS architecture (F2/F3) to avoid the impression that the project is only a local API.