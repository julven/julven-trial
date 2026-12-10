# CS Septic & Services — Website Blueprint

A single-page marketing website for CS Septic & Services, a licensed septic repair and installation company based in South Carolina.

## Stack

- Plain HTML/CSS (no build step)
- [Bootstrap 5.3](https://getbootstrap.com/) via CDN
- [Google Fonts](https://fonts.google.com/) — Archivo + Source Sans 3
- Inline SVG icon sprite

## File Structure

```
blueprint/
└── index.html   # Entire site — styles, markup, and minimal JS in one file
```

## Sections

| Section | Description |
|---|---|
| Top bar | Phone number + license/insurance notice |
| Header | Sticky nav with services dropdown and call button |
| Hero | Headline, free estimate form, trust badges |
| Trust strip | Licensed, local, fast response, Google rating |
| Services | Six service cards with photos |
| Call band | Emergency call-to-action band |
| Why us | Differentiators + stat panel |
| Reviews | Three placeholder review cards (replace before launch) |
| Process | 3-step "how it works" |
| Service area | Town pills for South Carolina coverage area |
| Final CTA | Contact info + second estimate form |
| Footer | Nav links, services, contact |

## Before Launch

- Replace `(555) 010-0123` with the real phone number throughout
- Replace placeholder Google review cards (marked with `<!-- Placeholder reviews -->`) with real ones
- Confirm the service area towns with the client
- Verify Google Drive image URLs are publicly accessible and permanent
- Add real Privacy Policy and Terms pages
- Wire up the estimate forms to a backend or service (e.g. Formspree, Netlify Forms)

## Development

No build tools required. Open `index.html` directly in a browser or serve it with any static file server:

```bash
npx serve .
# or
python -m http.server
```
