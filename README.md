# Route61 Dispatch — Truck Dispatch Company Website

Built with Vite + React, React Router, and Bootstrap 5, following the coding standards
in `react-coding-standards.md`.

## Setup

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Project Structure

```
src/
├── assets/              # (empty — add your own images/logos here)
├── components/          # Navbar, Footer, Hero, ServiceCard, TestimonialCard
├── data/                # services.js, testimonials.js, drivers.js — edit content here
├── pages/                # Home, Services, Drivers, Contact
├── App.jsx              # routes defined here
└── main.jsx             # entry point
```

## What to customize before submitting

- [ ] Replace placeholder company name "Route61 Dispatch" if you want a different name
- [ ] Add real images to `src/assets/` and reference them in `Hero.jsx` / components
- [ ] Update phone/email in `Footer.jsx` and `Contact.jsx`
- [ ] Edit content in `src/data/*.js` — this is the only place you need to touch to change
      services, testimonials, or driver info
- [ ] Test responsiveness at mobile (375px), tablet (768px), desktop (1280px+)
- [ ] Commit incrementally with clear messages (see coding standards doc)

## Design system

- **Colors:** asphalt navy, concrete gray, signal orange, steel blue, caution yellow
  (all defined as CSS variables in `src/index.css`)
- **Type:** Oswald (headings), Inter (body), Roboto Mono (labels/stats)
- **Signature motif:** dashed "route line" section dividers + highway-shield numbering
  on service cards, echoing the trucking/logistics subject
