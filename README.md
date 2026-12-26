# Muhammad Haroon — Personal & Professional Portfolio

A modern, responsive personal portfolio website built with **React**, **TypeScript**, **Tailwind CSS**, and **Lucide Icons**, designed for **Muhammad Haroon** (*Data Analyst | Educator | AI & Data Science Enthusiast*).

## Highlights
- Premium dark navy palette (`#071426`, `#0D1F38`, `#112944`, `#2389FF`, `#35D5F2`) with a crisp light/dark theme toggle
- Fully responsive layout with sticky navigation, active section indicator, smooth scrolling, and back-to-top button
- Strictly factual structure — **no fabricated photos, dates, awards, testimonials, emails, URLs, skill percentages, or fake completed projects**
- Centralized editing via [`src/data/siteConfig.ts`](src/data/siteConfig.ts)
- Interactive certificate preview modal, filterable project gallery with detail modal, validated contact form with setup instructions, and custom 404 page
- SEO-friendly metadata, Open Graph tags, JSON-LD `Person` schema, and custom geometric SVG favicon

## Getting Started

```bash
npm install
npm run dev
```

To type-check and build for production:

```bash
npm run lint
npm run build
npm run preview
```

## Customization

See [`CUSTOMIZATION_GUIDE.md`](CUSTOMIZATION_GUIDE.md) for instructions on replacing:
- Profile photograph (`public/images/profile.jpg`)
- Certificate images & metadata
- CV PDF (`public/cv/muhammad-haroon-cv.pdf`)
- Employment dates & details
- Project placeholders
- Email, social URLs, and live contact form endpoint
