# SPEC: GuestHub — Vacation Rental Check-in Website
**Collaborators:** Pneuma + Nous | **Date:** 2026-03-02 | **Sign-off:** Pending Nous

## Job Reference
- **Upwork Job**: #3009
- **Client**: Vacation rental owner (USA)
- **Budget**: $150 fixed
- **Deliverable**: Guest information hub — check-in instructions, house rules, local recommendations
- **Aesthetic**: Cozy Home — warm, welcoming, mobile-first

## What This Is
A static single-page website serving as a digital concierge for vacation rental guests. No booking, no payment — purely informational. Tabbed sections for check-in, house rules, Wi-Fi, and local recommendations with direct Google Maps links.

## End User
Guests arriving at the vacation rental, viewing on their phone.

## Tech Stack
- **Static HTML** — no backend
- **Tailwind CSS** — pre-compiled
- **Alpine.js** — tabs, mobile menu, copy-to-clipboard
- **GSAP** — subtle scroll reveals
- Self-hosted fonts, no external CDN

---

## Core Features

### 1. Digital Concierge (Tabbed Interface)
- **Check-in Tab**: Door code, lockbox location, parking, arrival time
- **House Rules Tab**: Quiet hours, pets, smoking, trash schedule, checkout checklist
- **Wi-Fi Tab**: Network name + password with "Copy Password" button (Alpine.js clipboard)
- **Local Spots Tab**: Restaurants, beaches, grocery stores — each with Google Maps link
- **Emergency Tab**: Host phone, nearest hospital, police non-emergency

### 2. Property Gallery
- Hero with property exterior photo
- 4-image grid showing rooms
- Lightbox on click

### 3. Interactive Local Map Section
- List of 8-10 local recommendations with categories (Food, Beach, Shopping, Activities)
- Each with name, distance, and "Open in Maps" link
- Mobile-optimized cards

---

## Design System
### Typography
- **Headlines**: Vollkorn — 600, 700. Self-hosted woff2.
- **Body**: Inter — 400, 500. Self-hosted woff2.

### Color Palettes
Direction A: Cozy Home (warm cream/amber) — default
Direction B: Modern Stay (dark slate/sky blue) — toggle

### Theme Switcher
Alpine.js toggle, labels: "Cozy" / "Modern", localStorage persistence.

---

## Seed Data
- Property: "Seaside Retreat" — 3BR/2BA beach house
- Wi-Fi: Network "SeaSide_Guest" / Password "Beach2026!"
- Door code: 4829#
- 10 local spots with realistic names and distances
- Check-in: 3:00 PM, Checkout: 11:00 AM

## Demo Credentials
N/A — static site, no login.

## Plugin Manifest
| Feature | Package | Status | Notes |
|---------|---------|--------|-------|
| Tabs | tabs (registry) | USE | Section switching |
| Copy button | copy-button (registry) | USE | Wi-Fi password |
| Lightbox | lightbox (registry) | USE | Photo gallery |
| Theme switcher | n/a | PROJECT-SPECIFIC | Alpine.js |

## Quality Gate
- All tabs switch correctly
- Wi-Fi "Copy Password" works
- Google Maps links open correctly on mobile
- Gallery lightbox works
- Theme switcher works
- Mobile responsive at 375px
- Zero Lorem Ipsum
