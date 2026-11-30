[![CI](https://github.com/EffectiveRange/effective-range-api/actions/workflows/ci.yaml/badge.svg)](https://github.com/EffectiveRange/effective-range-api/actions/workflows/ci.yaml)

# effective-range-api

Public API of the Effective Range systems

## Development and validation

Local development and CI use the same devcontainer, which installs locked npm
dependencies with `npm ci`. Open the repository in a devcontainer-capable editor
and run:

```bash
npm run build
```

This cleans `dist/`, renders the API root, joins the modular definitions, lints
the assembled specification with Redocly, and generates YAML and JSON:

- `dist/effective-range-api_<version>.yaml`
- `dist/effective-range-api_<version>.json`

For validation without JSON generation, run `npm run validate`. Run
`npm run convert` afterward to convert the assembled YAML to JSON.
Both `build` and `validate` remove existing contents of `dist/`.

Edit API modules in `openapi/*.yaml` and shared metadata in
`openapi/api-root.yaml.template`, not the generated files in `dist/`.
Assembly automatically runs `npm run render` to render
`openapi/api-root.yaml.template` into `dist/api-root.yaml`. The version comes
from the shared `get-version` script, which uses `RELEASE_TAG` when set and
otherwise `git describe --tags`. Rendering and artifact naming remove a leading
`v`: an exact `v0.3.0` tag
renders as `0.3.0`; later commits include Git's commit-distance/hash suffix.
For release builds, `RELEASE_TAG` takes precedence over `git describe` so that
metadata and filenames always use the triggering tag. Without `RELEASE_TAG`,
at least one reachable tag is required. CI fetches full history and tags.

CI validates the OpenAPI specification on pull requests and pushes to `main`,
and on version tag pushes. Release assets are uploaded only after validation
passes. Both CI jobs run their npm commands inside the devcontainer.

## Releases

Push a version tag such as `v0.3.0`.
Only pushed version tags trigger release automation; publishing a GitHub Release
for an existing tag does not trigger a new workflow run.
CI verifies the generated JSON version before creating or updating a release.
CI creates a release if needed, replaces existing release notes with generated
notes, and uploads the assembled OpenAPI YAML and its JSON equivalent as release
assets (replacing assets with the same names):

- `effective-range-api_0.3.0.yaml`
- `effective-range-api_0.3.0.json`

## API contract

Protected endpoints use bearer authentication defined in the specification.
Errors use RFC 9457 problem details (`application/problem+json`); missing or
invalid bearer tokens produce `401` with a `WWW-Authenticate` challenge.
Authentication credential failures and malformed requests also use problem
details. Implementations must honor the documented error responses, required
token fields and device IDs, email format, and port range.

Collection responses remain unpaginated arrays with their existing nested
resources. Pagination and optional expansion are deferred to a future API
contract change.
