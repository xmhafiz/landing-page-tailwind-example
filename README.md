# Greenwood Academy Landing Page

Responsive landing page built with Vite and Tailwind CSS 4 for Greenwood Academy. It includes anchored navigation, a sticky header, and sectioned content for programs, statistics, gallery, and team, plus a dedicated teal-themed login page.

![Image](screenshot.png)

## Features

- Sticky global navigation with smooth-scroll anchors and a desktop login CTA button.
- Hero, about, stats, gallery, leadership, programs, facilities, community, and newsletter sections, each with unique IDs for deep linking.
- Tailwind-based styling with teal as the primary accent color, including the login form.

## Tech Stack

- [Vite](https://vitejs.dev/) for lightning-fast dev server and build tooling.
- [Tailwind CSS 4](https://tailwindcss.com/docs/v4) (via `@tailwindcss/vite`) for utility-first styling.
- Vanilla HTML for the landing-page structure and login view.

## Getting Started

Prerequisites:

- [Node.js](https://nodejs.org/) 18 or newer
- npm (ships with Node)

### Installation

```bash
npm install
```

Installs all dependencies, including Vite and Tailwind CSS.

### Development

```bash
npm run dev
```

Starts the Vite dev server (default: <http://localhost:5173/>) with hot module replacement for instant feedback.

### Production Build

```bash
npm run build
```

Generates an optimized production bundle in `dist/`.

### Preview Production Build

```bash
npm run preview
```

Serves the production build locally so you can verify the output before deploying.

## Customization Tips

- Adjust styles or add utilities in `src/style.css` (Tailwind handles compiling them into the final CSS).
- Content is defined in `index.html` and `login.html`. Each major section already has an `id`, so you can easily add new nav links or buttons that deep link into the page.

## License

Licensed under the MIT license
