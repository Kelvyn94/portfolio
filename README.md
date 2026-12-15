# Kelvin Njoroge Macharia — Portfolio

Personal portfolio for a Kenya-based software developer focused on business systems, web applications, APIs and data tools.

## Technology

- Semantic HTML5
- CSS3 (responsive layout, design tokens, reduced-motion support)
- Vanilla JavaScript
- Google Fonts (DM Sans, Manrope and DM Mono)

This is intentionally a lightweight static site. It has no application framework, build step or runtime dependency.

## Project structure

```
portfolio/
├── index.html
├── README.md
├── assets/
│   ├── favicon.svg
│   ├── og-image.svg
│   ├── screenshots/
│   └── videos/
└── writing/
    ├── index.html
    ├── research-*.html
    └── technical-*.html
```

## Local preview

Open `index.html` directly in a browser, or run a static server from this directory:

```bash
npx serve .
```

## Quality checks before publishing

- Check the page at mobile, tablet and desktop widths.
- Test all project, writing and contact links.
- Confirm keyboard navigation and visible focus styles.
- Confirm images and videos load before reintroducing them into project cards.
- Keep project status labels and technical claims aligned with the actual state of each repository.
- Do not publish personal CV details, client information or unverified usage metrics in screenshots.

## Deployment

The portfolio is configured for static hosting on Vercel. No build command or output-directory override is required.

Update the canonical URL and Open Graph image URL in `index.html` if the production domain changes.
