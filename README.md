# api-versioning-doctor

A tiny zero-dependency CLI that audits API versioning snapshots for clear lifecycle policy, deprecation metadata, stable version selection, and client-safe evolution.

```bash
npx api-versioning-doctor snapshot.json --profile strict
curl https://example.com/api-versioning.json | npx api-versioning-doctor - --format markdown
```

## Why people use it

API versioning gets messy fast: deprecated endpoints linger, SDKs target unclear defaults, `Sunset` headers are missing, and breaking changes ship without migration notes. This tool turns a small JSON snapshot into an actionable checklist for docs, platform, and API review.

## Snapshot shape

```json
{
  "currentVersion": "v2",
  "path": true,
  "headers": { "API-Version": "v2", "Deprecation": "false", "Sunset": "Wed, 01 Jul 2027 00:00:00 GMT" },
  "policy": { "compatibilityWindow": "12 months", "noSilentBreakingChanges": true },
  "versions": [{ "name": "v1", "status": "deprecated", "deprecatedAt": "2026-01-01", "sunsetAt": "2027-01-01" }],
  "endpoints": [{ "path": "/v1/users", "versions": ["v1"], "status": "deprecated", "replacement": "/v2/users" }]
}
```

## Checks

- Current version exists in the supported versions list.
- Version names are consistent and non-duplicated.
- Version selection mechanism is explicit: path, header, query, or media type.
- Deprecated versions include `deprecatedAt`, `sunsetAt`, and migration guides.
- Deprecated endpoints include sunset dates and replacement routes.
- Breaking changes name the version where they were introduced.
- Strict mode expects changelog, migration docs, SDK mapping, and no-silent-breaking-change policy.
- Response headers include `API-Version`, `Deprecation`, `Sunset`, and `Link` where useful.

## CLI

```text
api-versioning-doctor <snapshot.json> [options]
  --profile <basic|strict>
  --format <text|json|markdown>
  --fail-on-error
  --fail-on-warning
```

## CI example

```yaml
- run: npx api-versioning-doctor api-versioning.json --profile strict --fail-on-warning
```
