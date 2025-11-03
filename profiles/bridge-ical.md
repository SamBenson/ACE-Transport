# iCalendar Bridge Transport Profile

**Status:** Draft v0.1

## Overview

The iCalendar Bridge provides HTTP endpoints that serve iCalendar (.ics) files derived from ACE envelopes. This enables compatibility with existing calendar clients that consume iCal format.

## Endpoints

### Calendar Feed

**Endpoint:** `/ace/calendar.ics`  
**Method:** `GET`  
**Content-Type:** `text/calendar; charset=utf-8`

Returns a complete iCalendar file containing all events from the publisher's ACE feed.

### Individual Event

**Endpoint:** `/ace/events/{uid}.ics`  
**Method:** `GET`  
**Content-Type:** `text/calendar; charset=utf-8`

Returns a single VEVENT for the specified event UID.

## ACE → iCalendar Mapping

| ACE Field | iCalendar Property | Notes |
|-----------|-------------------|-------|
| `event.uid` | `UID` | Direct mapping |
| `event.title` | `SUMMARY` | Direct mapping |
| `event.description` | `DESCRIPTION` | Direct mapping |
| `event.start` | `DTSTART` | Convert ISO 8601 to iCal date-time |
| `event.duration` | `DURATION` | Convert ISO 8601 duration to iCal duration |
| `event.location` (string) | `LOCATION` | Direct mapping |
| `event.location` (object) | `LOCATION` | Use `title` field |
| `event.status` | `STATUS` | Map: `confirmed` → `CONFIRMED`, `cancelled` → `CANCELLED`, `tentative` → `TENTATIVE` |
| `issued_at` | `DTSTAMP` | Use `issued_at` as the timestamp |
| `version` | `SEQUENCE` | Use `version` as sequence number |
| `event.participants` | `ATTENDEE` | Convert each participant to `ATTENDEE` with `CN` and `ROLE` |
| `event.recurrenceRule` | `RRULE` | Direct mapping if present |
| `event.timeZone` | `TZID` | Include in `DTSTART`/`DTEND` if specified |

### Additional Properties

Publishers MUST include:

- `PRODID`: Product identifier (e.g., `-//ACE Project//ACE Bridge//EN`)
- `VERSION`: `2.0`
- `CALSCALE`: `GREGORIAN`
- `METHOD`: `PUBLISH` (for calendar feeds)

## Caching Guidance

Publishers SHOULD include caching headers:

- `ETag`: Based on the event's `version` and `issued_at`
- `Last-Modified`: Set to `issued_at` timestamp
- `Cache-Control`: `public, max-age=3600` (1 hour default)

Receivers MAY use conditional requests (`If-None-Match`, `If-Modified-Since`) to avoid re-fetching unchanged events.

## Example Request

```http
GET /ace/events/9f2b1@example.org.ics HTTP/1.1
Host: calendar.example.org
If-None-Match: "version-3-20251103T121200Z"
```

## Example Response

```http
HTTP/1.1 200 OK
Content-Type: text/calendar; charset=utf-8
ETag: "version-3-20251103T121200Z"
Last-Modified: Mon, 03 Nov 2025 12:12:00 GMT
Cache-Control: public, max-age=3600
Date: Mon, 03 Nov 2025 12:15:00 GMT

BEGIN:VCALENDAR
PRODID:-//ACE Project//ACE Bridge//EN
VERSION:2.0
CALSCALE:GREGORIAN
METHOD:PUBLISH
BEGIN:VEVENT
UID:9f2b1@example.org
DTSTAMP:20251103T121200Z
DTSTART:20251104T150000Z
DURATION:PT30M
SUMMARY:Design Review
DESCRIPTION:Review final wireframes and copy with product/design.
LOCATION:Room B4
STATUS:CONFIRMED
SEQUENCE:3
ATTENDEE;CN=Alex;ROLE=CHAIR:mailto:alex@example.org
ATTENDEE;CN=Sam;ROLE=REQ-PARTICIPANT:mailto:sam@example.org
END:VEVENT
END:VCALENDAR
```

## Example 304 Not Modified Response

```http
HTTP/1.1 304 Not Modified
ETag: "version-3-20251103T121200Z"
Date: Mon, 03 Nov 2025 12:15:00 GMT
```

## References

- [ACE Specification v0.1](https://github.com/acespec/ace-spec)
- [Discovery](../discovery/well-known-ace.md)
- [Example iCalendar file](../examples/ical/sample.ics)
- [RFC 5545](https://tools.ietf.org/html/rfc5545) — iCalendar specification

