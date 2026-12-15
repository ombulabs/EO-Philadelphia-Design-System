# EventRow

One event in a list: date line, event title, venue or note, an optional Save the date tag, and the event's QR code on the right.

- **Date line:** `event-date` style in `eo-blue`, in the brand date format: `Sat, Jan 9, 2027 · 6:30-10:30 PM`.
- **Title:** `event-title` style in `eo-navy`, the official event name, at most two lines.
- **Venue / note:** `meta` style in `ink-2`: `Porter, Ambler`. Leave it out when there's no venue yet.
- **Save the date:** add a SaveTheDateTag under the title when registration isn't open.
- **QR code:** to the event's own page, `qr-card` / `qr-page` / `qr-slide` size for the medium, with `space-3` or more between text and code. No event page yet: no QR code; the text takes the full width.
- Rows stack with a 1px `rule` hairline between them; the list starts under a heading with a 3px navy rule.
- What the consumer provides: date, time, title, venue, registration state and the event URL.
