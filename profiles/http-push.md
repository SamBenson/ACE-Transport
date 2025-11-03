# HTTP Push Transport Profile

**Status:** Draft v0.1  
**Media Type:** `application/ace+json`

## Overview

The HTTP Push transport delivers ACE envelopes via HTTP POST requests. Publishers send updates to receivers' endpoints, which MUST verify signatures and handle idempotency.

## Endpoint Requirements

Publishers MUST POST ACE envelopes to a receiver-defined endpoint URL. The receiver MUST provide this endpoint during subscription or registration.

### Request

**Method:** `POST`  
**Content-Type:** `application/ace+json`  
**Body:** Valid ACE envelope (per [ACE Spec v0.1](https://github.com/acespec/ace-spec))

### Headers

Receivers MAY require additional headers for authentication, rate limiting, or routing:

- `Ace-Delivery-Id` (SHOULD): Unique identifier for this delivery attempt, enabling idempotency checks
- `Ace-Event-Uid` (SHOULD): The `event.uid` from the envelope payload (for quick lookups)
- `Ace-Version` (SHOULD): The `version` field from the envelope (for version conflict detection)
- `User-Agent` (MAY): Publisher identification string

### Response Codes

Receivers MUST respond with appropriate HTTP status codes:

- `202 Accepted`: Envelope received and queued for processing
- `409 Conflict`: Version conflict (e.g., receiver already has a newer version)
- `422 Unprocessable Entity`: Envelope is invalid (malformed JSON, schema violation)
- `415 Unsupported Media Type`: Content-Type is not `application/ace+json`
- `401 Unauthorized`: Authentication required but missing or invalid
- `429 Too Many Requests`: Rate limit exceeded (retry after `Retry-After` header)
- `500 Internal Server Error`: Server error (retry with exponential backoff)

### Retry Policy

Publishers MUST implement exponential backoff for transient failures:

- Initial retry: 1 second
- Maximum retry interval: 300 seconds (5 minutes)
- Maximum retry attempts: 10
- Retry on: `429`, `500`, `502`, `503`, `504`, network errors
- MUST NOT retry on: `409`, `422`, `415`, `401`

### Idempotency

Receivers MUST treat duplicate deliveries as idempotent. The `Ace-Delivery-Id` header SHOULD be used to deduplicate. If absent, receivers MAY use a combination of `publisher` + `version` + `issued_at` as a fallback idempotency key.

Receivers MUST return `202 Accepted` for duplicate deliveries (same `Ace-Delivery-Id` or equivalent idempotency key), even if the envelope was already processed.

## Signature Verification

Receivers MUST verify the JWS signature before processing the envelope:

1. Extract `sig.kid` from the envelope
2. Resolve the JWKS document from the URI (with fragment support, e.g., `https://example.com/.well-known/ace.jwks#key1`)
3. Fetch and cache the JWKS (respecting `Cache-Control` headers)
4. Verify the `sig.jws` signature using the algorithm specified in `sig.alg`
5. Reject with `422` if signature verification fails

Receivers SHOULD cache JWKS documents for at least 1 hour (or as indicated by `Cache-Control`).

## Version Monotonicity

Receivers MUST enforce version monotonicity per publisher:

- If `version` is less than or equal to the last known version for this `publisher` and `event.uid`, the receiver SHOULD return `409 Conflict` unless the envelope is identical (idempotent replay).
- Receivers MUST accept envelopes where `version` is greater than the last known version.

## Example Request

```http
POST /ace/webhook HTTP/1.1
Host: receiver.example.com
Content-Type: application/ace+json
Ace-Delivery-Id: 550e8400-e29b-41d4-a716-446655440000
Ace-Event-Uid: 9f2b1@example.org
Ace-Version: 3
Content-Length: 512

{
  "spec": "ACE/0.1",
  "publisher": "https://calendar.example.org",
  "version": 3,
  "issued_at": "2025-11-03T12:12:00Z",
  "event": {
    "@type": "jsevent",
    "uid": "9f2b1@example.org",
    "title": "Design Review",
    "start": "2025-11-04T15:00:00Z",
    "duration": "PT30M"
  },
  "sig": {
    "alg": "EdDSA",
    "kid": "https://calendar.example.org/.well-known/ace.jwks#key1",
    "jws": "eyJhbGciOiJFZERTQSIsImtpZCI6Imh0dHBzOi8vY2FsZW5kYXIuZXhhbXBsZS5vcmcvLndlbGwtS25vd24vYWNlLmp3a3Mja2V5MSJ9..."
  }
}
```

## Example Response

```http
HTTP/1.1 202 Accepted
Content-Type: application/json
Date: Mon, 03 Nov 2025 12:12:01 GMT

{
  "status": "accepted",
  "delivery_id": "550e8400-e29b-41d4-a716-446655440000",
  "processed_at": "2025-11-03T12:12:01Z"
}
```

## Example Error Response (Version Conflict)

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
Date: Mon, 03 Nov 2025 12:12:01 GMT

{
  "error": "version_conflict",
  "message": "Receiver already has version 4 for this event",
  "current_version": 4,
  "received_version": 3
}
```

## Example Error Response (Invalid Signature)

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Date: Mon, 03 Nov 2025 12:12:01 GMT

{
  "error": "signature_verification_failed",
  "message": "JWS signature verification failed"
}
```

## References

- [ACE Specification v0.1](https://github.com/acespec/ace-spec)
- [OpenAPI Specification](../openapi/ace-http-push.yml)
- [Conformance Checklist](../conformance/http-push-checklist.md)
- [Discovery](../discovery/well-known-ace.md)
- [RFC 7515](https://tools.ietf.org/html/rfc7515) — JSON Web Signature (JWS)
- [RFC 7517](https://tools.ietf.org/html/rfc7517) — JSON Web Key (JWK)

