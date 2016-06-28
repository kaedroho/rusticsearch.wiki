## Phase 1 (completed!)

_the "just get it working" phase_

Quickly as possible, write something that passes all the search tests for Wagtail CMS

[x] Initial project setup
[x] Mappings
[x] "simple" and "edgengram" analyzers
[x] Simple flat, in-memory document index (not inverted)
[x] Simple ranked retrieval
[x] Create/Delete index API
[x] Search/Count API
[x] Put/Get/Delete document API
[x] Put mapping API
[x] Bulk insert API

## Phase 2 (ETA early july 2016)

_the "tidy things up" phase_

Tidying up the code written in phase 1. Adding tests. Starting some of the groundwork for phase 3

[x] Rewrite query parser
[x] Mapping registry
[x] Term/Token data structures
[x] Multi-value fields
[ ] Rationalise query types
[ ] Multiple backend support

## Phase 3 (ETA Autumn 2016)

_the "make it work properly" phase_

[ ] Search on inverted index
[ ] Configurable analyzers
[ ] Snowball integration
[ ] Advanced scoring functions
[ ] Persistence
[ ] rusticctl (management CLI)
[ ] Community management (setup mailing list, contributor guidelines, docs, etc)
[ ] Release 0.1!