# BM Blog

A lightweight personal blog scaffold built with Eleventy and Tailwind CSS.

## Scripts

- `npm run dev` starts Tailwind in watch mode and the local Eleventy development server.
- `npm run build` builds Tailwind CSS and the static site into `_site/`.
- `npm run build:css` builds only the Tailwind stylesheet.

## Structure

- `src/index.njk` is the home page.
- `src/about.md` is the about page.
- `src/blog.md` is the blog index.
- `src/posts/` is where blog posts will live later.
- `src/_data/site.js` contains navigation, profile, social, and card placeholder data.
- `src/_includes/layouts/base.njk` is the shared page layout.
- `src/assets/css/tailwind.css` is the Tailwind source stylesheet.
