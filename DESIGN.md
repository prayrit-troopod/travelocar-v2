---
name: TravelOCar v2 (editorial chauffeur)
description: Second concept. Quiet, editorial, photography-led chauffeur-service feel taken from the reference page the user saved (D:\Downloads\The Global Chauffeur Service _ Blacklane.html). Design language only; TravelOCar's own logo, content and photos. Mobile first.
colors:
  ink: "#0F1319"        # text, primary pill buttons, footer
  grey: "#6E6E73"       # secondary text, eyebrows
  line: "#E3E7EB"
  canvas: "#FFFFFF"
  warm: "#FBF8F2"       # warm off-white bands
  cool: "#EEF1F3"       # cool grey surfaces (fleet tiles, inputs)
  amber: "#F4AC3A"      # TravelOCar logo amber: tiny signals only (ticks, stars, selected dates, focus)
typography:
  display: Cormorant Garamond 500 (Google Fonts; changed from Instrument Serif on 12 Dec 2026). Its x-height is small, so display sizes run about 10% larger than they would in Instrument Serif. Lining numerals site-wide. Short sentences ending in a full stop.
  text: Manrope 400/500/600 (Google Fonts; changed from Geist); body 16-18px, eyebrow 15-16px grey 500
rounded: {inputs: 8px, cards: 16px, caption panels: 8px, buttons: pill}
---

## Rules
- Mobile first; each section fits one phone screen.
- Headlines are short, calm statements in the serif ("Arrive ready.") with a one-line grotesk subheadline. No uppercase, no eyebrow bars.
- Photography carries the page. Image cards put the text on a frosted glass panel (white 70%, 16px blur, 1px white border) inside the photo.
- One primary action style: ink pill. Secondary: white pill with a hairline. Amber is never a button fill.
- Generous whitespace, few colours, no heavy shadows (only the booking card and dropdowns float).
- Icons: Phosphor only. Blank number plates and brand names on cars.
- Motion: the hero scrolls away normally; the first content section is a pinned stage where the serif headline reveals word by word, then lifts and fades as the cards rise beneath it and settle at the top. Elsewhere: headings reveal word by word, photos wipe up from a soft crop, large photos drift with gentle parallax, numbers count up. All off under reduced motion.
- Never use the reference company's name, logo, app screenshots or photos.

## Layout width
- `.wrap` max-width 1760px with gutters `clamp(16px,4vw,64px)`: about 64px side margins on 1440 to 1920 screens. Do not go back to a narrow 1280px column.
- Wide screens use the extra width rather than enlarging everything: the service carousel shows 3.3 cards at 1500px and up, and the app phone grows to as much as 380px.
