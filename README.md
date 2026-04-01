# Geralt AI — Online AI Video Generator (React)

A modern marketing and landing experience for an **online AI video generator** product. Built with **React 19**, **React Router**, and **Bootstrap 5**, it includes hero sections, feature blocks, blog-style content, dark mode, carousels (react-slick), and a dedicated slider/form flow page.

## Features

- **React 19** with Create React App (`react-scripts`)
- **Routing** — Home (`/`) and slider form experience (`/SliderForm`)
- **Dark mode** via shared context
- **Responsive UI** with custom CSS, media queries, and Bootstrap
- **Bundled documentation** in the `Documentation/` folder (static HTML)

## Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- npm

## Getting started

```bash
npm install
npm start
```

The app runs at [http://localhost:3000](http://localhost:3000).

## Scripts

| Command        | Description                    |
| -------------- | ------------------------------ |
| `npm start`    | Development server             |
| `npm run build`| Production build → `build/`    |
| `npm test`     | Run tests                      |

## Environment

Optional: create a `.env` file in the project root (not committed). For example:

```bash
GENERATE_SOURCEMAP=false
```

## Project structure (overview)

- `src/page/` — Main pages (`Home`, `SliderForm`)
- `src/component/` — Reusable UI (footer, blog, marquee, dark mode, etc.)
- `src/assets/` — CSS and images/SVG
- `public/` — Static assets and HTML shell

## License & credits

This template is part of the **Geralt AI** theme family. See the `Documentation/` folder for theme-specific notes and credits.

---

Bootstrapped with [Create React App](https://github.com/facebook/create-react-app). Learn more in the [CRA documentation](https://facebook.github.io/create-react-app/docs/getting-started).
