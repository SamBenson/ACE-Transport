# ACE Discovery via /.well-known/ace.json

## Overview

Publishers SHOULD implement a discovery endpoint at `/.well-known/ace.json` to advertise supported transports, endpoints, and cryptographic keys.

## Endpoint

**URL:** `https://{publisher-domain}/.well-known/ace.json`  
**Method:** `GET`  
**Content-Type:** `application/json`

## Response Structure

```json
{
  "publisher": "https://calendar.example.org",
  "jwks": "https://calendar.example.org/.well-known/ace.jwks",
  "transports": [
    {
      "type": "http-push",
      "version": "0.1",
      "endpoint": "https://calendar.example.org/ace/webhook",
      "authentication": {
        "type": "bearer",
        "scheme": "https://example.org/auth"
      }
    },
    {
      "type": "http-feed",
      "version": "0.1",
      "endpoint": "https://calendar.example.org/ace/feed"
    },
    {
      "type": "ical-bridge",
      "version": "0.1",
      "calendar_endpoint": "https://calendar.example.org/ace/calendar.ics",
      "event_endpoint_template": "https://calendar.example.org/ace/events/{uid}.ics"
    }
  ]
}
```

### Fields

- `publisher` (MUST): Canonical base URL of the publisher (matches `publisher` field in ACE envelopes)
- `jwks` (MUST): URL to the JWKS document containing signing keys
- `transports` (MUST): Array of supported transport profiles

### Transport Object

Each transport object contains:

- `type` (MUST): Transport identifier (`http-push`, `http-feed`, `ical-bridge`, etc.)
- `version` (MUST): Profile version (e.g., `"0.1"`)
- `endpoint` (SHOULD): Primary endpoint URL for the transport
- Additional fields as profile-specific (e.g., `calendar_endpoint`, `event_endpoint_template` for iCal bridge)

## Caching

Publishers SHOULD include appropriate caching headers:

- `Cache-Control: public, max-age=3600` (1 hour default)
- `ETag`: Based on the discovery document content

Receivers MAY cache the discovery document for up to the `max-age` duration. Receivers SHOULD re-fetch if transport configuration changes.

## Example Request

```http
GET /.well-known/ace.json HTTP/1.1
Host: calendar.example.org
```

## Example Response

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=3600
ETag: "abc123def456"
Date: Mon, 03 Nov 2025 12:00:00 GMT

{
  "publisher": "https://calendar.example.org",
  "jwks": "https://calendar.example.org/.well-known/ace.jwks",
  "transports": [
    {
      "type": "http-push",
      "version": "0.1",
      "endpoint": "https://calendar.example.org/ace/webhook"
    },
    {
      "type": "ical-bridge",
      "version": "0.1",
      "calendar_endpoint": "https://calendar.example.org/ace/calendar.ics",
      "event_endpoint_template": "https://calendar.example.org/ace/events/{uid}.ics"
    }
  ]
}
```

## References

- [ACE Specification v0.1](https://github.com/acespec/ace-spec)
- [HTTP Push Profile](../profiles/http-push.md)
- [iCal Bridge Profile](../profiles/bridge-ical.md)
- [HTTP Feed Profile](../profiles/http-feed.md)
- [RFC 5785](https://tools.ietf.org/html/rfc5785) — Defining Well-Known Uniform Resource Identifiers (URIs)

