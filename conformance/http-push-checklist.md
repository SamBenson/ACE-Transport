# HTTP Push Transport Conformance Checklist

## Receivers

### Request Handling

- [ ] MUST accept `POST` requests with `Content-Type: application/ace+json`
- [ ] MUST parse the request body as a JSON ACE envelope
- [ ] SHOULD extract and validate `Ace-Delivery-Id` header for idempotency
- [ ] SHOULD extract `Ace-Event-Uid` and `Ace-Version` headers for quick lookups

### Signature Verification

- [ ] MUST verify JWS signature before processing envelope
- [ ] MUST extract `sig.kid` and resolve JWKS document
- [ ] SHOULD cache JWKS documents (at least 1 hour or per `Cache-Control`)
- [ ] MUST reject with `422` if signature verification fails
- [ ] MUST support JWKS URI fragments (e.g., `#key1`)

### Version Monotonicity

- [ ] MUST enforce version monotonicity per publisher + event UID
- [ ] MUST return `409 Conflict` if received version ≤ last known version (unless identical/idempotent)
- [ ] MUST accept envelopes where version > last known version

### Idempotency

- [ ] MUST treat duplicate deliveries as idempotent
- [ ] MUST use `Ace-Delivery-Id` as primary idempotency key
- [ ] MAY use `publisher` + `version` + `issued_at` as fallback idempotency key
- [ ] MUST return `202 Accepted` for duplicate deliveries (even if already processed)

### Response Codes

- [ ] MUST return `202 Accepted` for successfully received envelopes
- [ ] MUST return `409 Conflict` for version conflicts
- [ ] MUST return `422 Unprocessable Entity` for invalid envelopes
- [ ] MUST return `415 Unsupported Media Type` for wrong Content-Type
- [ ] MUST return `401 Unauthorized` if authentication required but missing/invalid
- [ ] MUST return `429 Too Many Requests` with `Retry-After` header when rate limited
- [ ] MUST return `500` for server errors (indicates retryable failure)

### Error Responses

- [ ] MUST return JSON error responses with `error` and `message` fields
- [ ] SHOULD include additional context (e.g., `current_version`, `received_version` for conflicts)

## Publishers

### Request Formation

- [ ] MUST send `POST` requests with `Content-Type: application/ace+json`
- [ ] SHOULD include `Ace-Delivery-Id` header (UUID format recommended)
- [ ] SHOULD include `Ace-Event-Uid` header (matches `event.uid`)
- [ ] SHOULD include `Ace-Version` header (matches `version` field)
- [ ] MAY include `User-Agent` header for identification

### Retry Policy

- [ ] MUST implement exponential backoff for transient failures
- [ ] MUST retry on: `429`, `500`, `502`, `503`, `504`, network errors
- [ ] MUST NOT retry on: `409`, `422`, `415`, `401`
- [ ] MUST use initial retry interval of 1 second
- [ ] MUST cap maximum retry interval at 300 seconds (5 minutes)
- [ ] MUST limit maximum retry attempts to 10
- [ ] MUST respect `Retry-After` header when present

### Envelope Construction

- [ ] MUST send valid ACE envelopes per ACE Spec v0.1
- [ ] MUST include all required fields: `spec`, `publisher`, `version`, `issued_at`, `event`, `sig`
- [ ] MUST use correct `spec` value: `"ACE/0.1"`
- [ ] MUST ensure `version` is monotonic and increasing
- [ ] MUST include valid JWS signature in `sig.jws`
- [ ] MUST set `sig.kid` to resolvable JWKS URI

### Error Handling

- [ ] MUST handle `409 Conflict` as non-retryable (version conflict)
- [ ] MUST handle `422` as non-retryable (invalid envelope)
- [ ] MUST handle `415` as non-retryable (wrong Content-Type)
- [ ] MUST handle `401` as non-retryable (authentication failure)
- [ ] MUST log errors for debugging and monitoring

## References

- [HTTP Push Profile](../profiles/http-push.md)
- [OpenAPI Specification](../openapi/ace-http-push.yml)
- [ACE Specification v0.1](https://github.com/acespec/ace-spec)

