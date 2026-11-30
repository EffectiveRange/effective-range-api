# effective-range-api
Public API of the Effective Range systems

## Validation

CI checks OpenAPI structure and runs Spectral's OpenAPI lint rules. Lint errors
block releases; warnings highlight additional documentation improvements.

CI validates the OpenAPI specification on pull requests and pushes to `main`,
on version tag pushes, and when a GitHub Release is published. Release assets
are uploaded only after validation passes.

## Releases

Push a version tag such as `v0.2.0`, or publish a release for that tag on GitHub.
The tag version must match `info.version` in the OpenAPI specification.
CI creates a release if needed, replaces existing release notes with generated
notes, and uploads the original OpenAPI YAML and its JSON equivalent as release
assets (replacing assets with the same names):

- `effective-range-api_0.2.0.yaml`
- `effective-range-api_0.2.0.json`

## API contract

Protected endpoints use bearer authentication inherited from the specification.
Errors use RFC 9457 problem details (`application/problem+json`); missing or
invalid bearer tokens produce `401` with a `WWW-Authenticate` challenge.
Authentication credential failures and malformed requests also use problem
details. Implementations must honor the documented error responses, required
token fields and device IDs, email format, and port range.

Collection responses remain unpaginated arrays with their existing nested
resources. Pagination and optional expansion are deferred to a future API
contract change.
