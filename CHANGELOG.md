# Changelog

All notable changes will be documented in this file. The project follows semantic versioning once
the public API leaves alpha.

## [0.5.0.post1] - 2026-12-01

- Refresh PyPI project description to reflect the automatic authorization checks and executed coverage introduced through 0.5.0.
- Replace the hard-coded README version with a live PyPI badge and use absolute documentation links.
- Documentation and release metadata only; no authorization behavior changes.

## [0.5.0] - 2026-11-22

- Show executed authorization coverage and reasons for unchecked routes in Django and FastAPI.
- Add an optional `min_coverage` percentage for enforcing executed route coverage in CI.
- Exercise both successful checks and permission regressions against a session-authenticated
  Django/DRF application with SQLite and a FastAPI application with a lifespan.

## [0.4.0] - 2026-11-21

- Add `check_django()` to test built-in Django and Django REST Framework permission
  declarations without a configuration file.
- Validate login redirects and inferred DRF permission checks, with Python overrides for
  actor clients, statuses, concrete URLs, and JSON request bodies.

## [0.3.0] - 2026-11-21

- Add `check_fastapi(app)` to test anonymous rejection for required FastAPI security
  dependencies without a configuration file.
- Include built-in permission expectations and optional Python overrides for actor clients,
  response statuses, concrete resource paths, and JSON request bodies.

## [0.2.0] - 2026-11-21

### Added

- Internal framework adapter architecture with a generic fallback client adapter.
- First-class FastAPI/Starlette `TestClient` support through the `fastapi` optional extra.
- Automatic FastAPI and DRF adapter detection from actor client fixtures.
- Optional `authz_app` fixture for custom wrappers that hide their underlying application.
- FastAPI `APIRoute` discovery and authorization route-coverage reporting.
- Dedicated FastAPI and DRF adapter regression tests, including the minimum supported FastAPI.
- FastAPI coverage includes nested routers, mounted API routes, schema-hidden operations, and
  explicitly registered `HEAD` and `OPTIONS` methods.
- FastAPI documentation and a runnable example project.
- Clean-install smoke tests for built wheels and source distributions.

### Changed

- DRF request execution and route discovery now live behind the same adapter boundary used by
  FastAPI.
- Route coverage reports are framework-neutral. JSON reports use schema version 2 and expose
  `route_coverage` instead of the DRF-specific `drf_routes` object.
- `request.format` now represents adapter-neutral request intent. `json` is translated to DRF
  renderer semantics or FastAPI/HTTPX `json=` semantics as appropriate.
- FastAPI checks the endpoint's original response before redirects. Coverage requires a matching
  path and method, plus the route name when specified.
- CLI help and terminal reporting refer to API route coverage rather than assuming DRF.
- Source distributions deliberately include the complete test suite, including pytester setup.

### Compatibility

- Existing version 1 `authz-matrix.yml` contracts remain valid; no framework key is required.
- Existing DRF actor/resource fixtures and authorization tests keep the same public workflow.
- Generic custom clients retain method-name and `.generic()` fallback execution.

## [0.1.0] - 2026-08-15

### Added

- YAML authorization contracts for actors, resources, relationships, and outcomes.
- Pytest case generation through the `authz_contract` marker and `authz_case` fixture.
- DRF/Django client request execution with payload, query, header, and path-template support.
- Built-in allow, deny, conceal, and unauthenticated outcomes.
- DRF route discovery with terminal coverage, JSON reports, and CI thresholds.
- Python 3.10+ packaging, documentation, examples, and GitHub Actions validation.
