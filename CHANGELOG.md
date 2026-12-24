# Changelog

## [Unreleased]

## [0.2.1] - 2026-12-24

- Require opentelemetry-api 1.45.2 or newer in the package metadata and lock, excluding versions affected by CVE-2026-114603 and CVE-2026-126360.
- Update docutils in the release tooling to a version without known advisories, and refresh the server and legacy client locks.
- Pin CI actions to verified upstream releases.
- Introduce the README with a food intake comparison.
- Keep all tool, resource and scientific contracts unchanged.

## [0.2.0] - 2026-10-02

- Pilot the stable MCP Python SDK 2.2.0 with modern discovery and stateless HTTP while retaining legacy clients.
- Preserve all released tool/resource contracts and scientific semantics; add isolated SDK v1/v2 compatibility checks and released catalog fingerprints.
- Use public server identity and transport APIs, private catalog cache hints, and explicit HTTP/SSE security settings.

## [0.1.1] - 2026-10-01

- Update the Python MCP SDK to 1.30 and retain bounded HTTP requests and session lifecycle protections.
- Require patched AnyIO, cryptography, PyJWT and settings versions; patch release-tool pip and urllib3.
- Audit the complete frozen runtime, development and release-tool graph.
- Run scientific CI on Node 24 and regenerate release metadata without changing scientific models or qualification boundaries.

Release compatibility: require Starlette 1.7 or later within 1.x and add HTTPX2 to the development extra so the patched AnyIO stack passes warnings-as-errors transport tests.
