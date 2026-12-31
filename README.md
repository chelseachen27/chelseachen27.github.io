# siyuanchen.me

Chelsea (Siyuan) Chen's personal portfolio site, built with [Astro](https://astro.build/) and [Tailwind CSS](https://tailwindcss.com/).

## Project structure

```text
.github/workflows/deploy.yml   # Builds and deploys to GitHub Pages
public/                        # Profile photo and icons
src/
├── components/                # Page sections (About, Experience, Education, Skills, ...)
├── data/index.ts              # Most site content: bio, experience, education, skills
├── layouts/Layout.astro       # HTML shell, meta tags, fonts
├── pages/index.astro          # The page itself
└── styles/global.css          # Global styles
```

To update most of the site's text, edit `src/data/index.ts`.

## Development

Requires Node.js 22.23.4 or later.

```sh
npm install
npm run dev        # Start dev server at http://localhost:4321
npm run build      # Build to dist/
npm run preview    # Preview the production build locally
```

## Deployment

Pushing to `main` builds the site and deploys it to [GitHub Pages](https://pages.github.com/) with GitHub Actions.
