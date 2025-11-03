# HTTP Feed Transport Profile

**Status:** Planned

## Overview

The HTTP Feed transport provides a polling-based endpoint where receivers can fetch arrays of ACE envelopes. Publishers expose a feed endpoint that returns envelopes in reverse chronological order (newest first).

## Endpoint Structure

Publishers expose a feed endpoint (e.g., `/ace/feed`) that returns a JSON array of ACE envelopes.

### Query Parameters

- `since` (optional): ISO 8601 timestamp — return only envelopes with `issued_at` after this time
- `cursor` (optional): Opaque pagination token returned in previous response
- `limit` (optional): Maximum number of envelopes to return (default: 100, max: 1000)

### Pagination

Responses include a `cursor` field for pagination. Receivers use this cursor in subsequent requests to fetch the next page.

### Caching

Publishers SHOULD include `ETag` headers for feed responses. Receivers MAY use conditional requests (`If-None-Match`) to avoid re-fetching unchanged feeds.

### Response Format

```json
{
  "envelopes": [...],
  "cursor": "eyJpbmRleCI6MTAwfQ",
  "has_more": true
}
```

## Example Request

```http
GET /ace/feed?since=2025-11-03T00:00:00Z&limit=50 HTTP/1.1
Host: publisher.example.org
If-None-Match: "abc123"
```

## Example Response

```http
HTTP/1.1 200 OK
Content-Type: application/json
ETag: "def456"
Date: Mon, 03 Nov 2025 12:00:00 GMT

{
  "envelopes": [
    {
      "spec": "ACE/0.1",
      "publisher": "https://publisher.example.org",
      "version": 5,
      "issued_at": "2025-11-03T12:00:00Z",
      "event": {...},
      "sig": {...}
    }
  ],
  "cursor": "eyJpbmRleCI6NTB9",
  "has_more": false
}
```

## Status

This profile is planned and not yet fully specified. Contributions welcome.

