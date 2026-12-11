# Brian Cromley — Blue Horizon Design 03

A complete static multi-page website concept based on the supplied Brian Cromley seven-page content brief and the latest dark navy / silver / electric-blue reference image.

## Run locally

1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000` (or use VS Code Live Server).
4. Visit `http://localhost:8000`.
5. Open `index.html` if your static server uses a different port.

No Composer, Node, database or build step is required. All CSS, JavaScript and imagery are local.

## Main pages

- `index.html` — Home
- `about.html` — About Me
- `business.html` — Our Business
- `how-it-works.html` — How It Works
- `success-stories.html` — Success Stories
- `join.html` — Join My Team
- `contact.html` — Contact & Support

Legal drafts are in `legal/`.

## Design notes

- Deep navy / black, electric blue, cyan and silver palette.
- Responsive layout with extra scaling for wide 4K / ultrawide screens.
- Main portrait is a transparent 2412 × 2394 WebP; CSS uses `object-fit: contain` so the portrait is not cropped. The layout scales for 4K / ultrawide screens; the supplied portrait itself is high-resolution but not native 4K.
- Custom SVG globe and diamond visuals.
- Different section animation styles: side slides, rise, tilt, scale, clip reveal, flip and blur-to-focus.
- Scroll reveals replay on re-entry and reverse to their original position when leaving the viewport, including on upward scroll.
- Native details/summary FAQs, demo contact form, placeholder media actions and FAQ-only demo assistant.
- `prefers-reduced-motion` support.

## Important demo / approval status

This is a front-end approval concept only. It does not send contact messages, connect a live AI service, register users, or connect to XAB Club APIs. Referral URL, QR code, approved contact details, social URLs, biography, videos, event media and testimonial assets are intentionally placeholders.

XAB Club package thresholds, fees, rank claims and platform procedures must be checked against current official materials before launch. The 10X Diamond Executive, 2X Blue Diamond Executive and Worldwide First labels are shown only as they appear in the supplied artwork and require written confirmation by an authorised source. Do not add guaranteed returns or guaranteed affiliate income.

## Content source

Content structure and key copy are grounded in `Brian_Cromley_Seven_Page_Website_Content(1).docx` supplied with the request. Do not silently replace placeholder biography, testimonials or contact details with invented information.
