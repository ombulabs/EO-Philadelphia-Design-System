# EO Philadelphia Design System

The visual and writing system for **EO Philadelphia**, the Philadelphia chapter of the Entrepreneurs' Organization. Use it for event postcards, slides, one-pagers, social posts and anything else the chapter sends to members.

**Sources:** the chapter's brand guide (Katie, EO Philadelphia, December 2026), the official EO Philadelphia logo, the EO Global logo package (primary, short and circle icon), and the 2026 holiday postcard, events slide and A4 one-pager built from them. Nothing here is invented: when a value isn't in the brand guide, it comes from those finished pieces.

## Brand rules at a glance

- **Logo:** use the EO Philadelphia logo exactly as supplied. No redrawing, recoloring or cropping.
- **Font:** Roboto only.
- **Colors:** Navy `eo-navy` #0C0C31, White `eo-white` #FFFFFF and EO Blue `eo-blue` #3D46F2 lead. Accents, **one or two per piece**: Pink `eo-pink` #FF346E, Orange `eo-orange` #FA653C, Yellow `eo-yellow` #EFB82E, Green `eo-green` #1EA691. The only place all four accents appear together is the logo's rings and the ring motif that echoes them.
- **Voice:** warm, real and welcoming. EO is a community, never "networking".
- **Photos:** real members at real EO moments. No stock photos, no drink-focused images.
- **Dates:** `Sat, Jan 9, 2027 · 6:30-10:30 PM`

## Content fundamentals

- **Voice:** speak to members as part of the community: "Thank you for 35 years of entrepreneurs, connection and community. We can't wait to celebrate what's next with you in 2027." Avoid "networking", hype and sales language.
- **Event names:** use the chapter's official title exactly as published, in Title Case ("EO Accelerator Learning Day: People", "An Evening with Pat Croce").
- **Date and time:** three-letter weekday, three-letter month, day, year, then a middot and the time range with a plain hyphen: `Tue, Jan 19, 2027 · 8:30 AM-4:00 PM`. No en or em dashes.
- **Venue:** venue name, then town: `Residence Inn, Bala Cynwyd`. Leave the line out when there's no venue yet.
- **Not yet open for registration:** a yellow **Save the date** tag (see SaveTheDateTag).
- **Call to action:** "See all events and register at eophiladelphia.com/events", with a QR code to that page.
- **Casing:** Title Case for event names and headlines; sentence case for body copy; UPPERCASE only for eyebrows and footer labels.
- **Emoji:** none on printed or presented pieces.

## Visual foundations

- **Grounds:** navy (`surface-dark`) for fronts, covers and slide header bands; white (`surface-light`) for event lists and everything meant for printing. Print pieces stay white so they're easy on toner: no big navy floods on a one-pager.
- **Type:** Roboto Black (900) for headlines with tight tracking (-0.01 to -0.025em); Roboto Bold (700) for event titles and dates; Roboto Regular (400) for venues and body. Text styles are under Typography. 12px (9pt) is the smallest text on anything printed.
- **Color in use:** dates and links in `eo-blue` on white; eyebrows and URLs in `eo-yellow` on navy; secondary text in `ink-2`. Never set yellow, orange or green text on white (they fail contrast; see each token's note).
- **Lists:** events sit in rows split by 1px `rule` hairlines, under a heading with a 3px navy rule. Text sits left and the QR code right.
- **Shapes:** everything is square (`radius-none`) except rings. The ring motif (concentric rings in the accent colors, cut off by a corner) is the one decorative element. No gradients, shadows or illustrations.
- **Sign-off bar:** a short 2:1 bar of `eo-blue` and `eo-yellow`, bottom right of a card or along the bottom of a slide.
- **Margins:** at least `space-10` (40px) clear inside any printed edge; `space-page` (64px) on A4/Letter; `space-slide` (96px) on slides.

## Formats we've used

| Piece | Size | Notes |
|---|---|---|
| Postcard / holiday card | 7 x 5 in (672 x 480 px at 96 px/in) | Front navy with logo, greeting and ring motif; back white with the event list and an all-events QR footer |
| Events slide | 1920 x 1080 | Navy header band with logo, title and all-events QR; events in two columns |
| One-pager | A4 (794 x 1123 px) | White; title with logo at top; one column of events; all-events QR footer |

## Logos

See the Logos asset group. In short:

- **On navy:** `eo-philadelphia-inverse.png` (the chapter logo, white text). This is the preferred mark.
- **On white:** the chapter's navy-text logo isn't in this system yet. Until it is, use `eo-short-logo-color.png` (navy E with the colored rings) with "Philadelphia" set beside it in Roboto Regular, navy, about 65% of the mark's height. That pairing is a stand-in, not the official lockup: check with chapter leadership before it goes on anything official, and replace it as soon as the navy-text chapter logo is added here.
- EO Global marks (primary, short, circle icon) are for pieces about EO as a whole, not the chapter.

## Iconography

No icon set. Markers are QR codes, the Save the date tag, the ring motif and the color bar. Don't add icon fonts, emoji or drawn icons.

## QR codes

- Navy modules on white, with a clear white margin of at least four modules around the code.
- Sizes: `qr-card` 58px (about 0.6 in) on a 7 x 5 card, `qr-page` 80px on A4, `qr-slide` 132px on slides. Always test-scan a printed proof.
- One code per event with its own page, plus one for eophiladelphia.com/events in the footer.

## Components

- **EventRow:** date line, event title, venue or note, optional Save the date tag, and a QR code on the right.
- **SaveTheDateTag:** the yellow tag for events without registration yet.
- **AllEventsFooter:** the "See all events and register at" call to action with its QR code.
- **RingMotif:** concentric rings in the accent colors, cut off by a corner.

Each has a live preview and usage notes under Components.
