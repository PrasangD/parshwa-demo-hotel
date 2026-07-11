# The Riverside Inn — Boutique Hotel Demo

A single-page demo website for a fictional boutique hotel, **The Riverside Inn**, a comfortable stay in Dombivli West near Mumbai. Built as a portfolio / sales piece.

**Demo by [Parshwaventures](https://www.parshwaventures.co.in)** — a web & IT firm in Dombivli, India.

## What it is

A complete, production-quality marketing site for a small hotel, featuring:

- Sticky translucent header with smooth-scroll nav and a "Book Your Stay" CTA
- Inviting hero with a decorative check-in / check-out / guests booking bar
- About/Welcome, Rooms & Suites (Deluxe, Executive, Riverside Suite with ₹ pricing and per-room amenities)
- Amenities icon grid, image gallery, nearby attractions, guest testimonials
- Styled booking-enquiry form (check-in/out dates, guests, room type, message) with inline success message
- Contact details + embedded map, responsive footer

## How to view

Just open the file in any modern browser — no build step, no dependencies:

```
open index.html      # macOS
xdg-open index.html  # Linux
```

Or double-click `index.html`.

## Tech

- Single self-contained `index.html` — inline `<style>` and `<script>`, no frameworks or build tools
- Google Fonts (Cormorant Garamond + Jost)
- Vanilla JS: sticky-header shrink, hamburger menu, reveal-on-scroll via `IntersectionObserver`, form handling
- Photos via the Unsplash CDN; map via OpenStreetMap embed
- Mobile-first, fully responsive, semantic HTML5 with accessible focus states and alt text

> This is a demonstration site. Business name, address, phone, email and reviews are fictional; the booking form does not store or send data.
