# Agency

A modern, responsive landing page for a digital marketing/creative agency, built with React and Vite. Features light/dark theming, a custom animated cursor, and smooth sections for services, portfolio, team, and contact.

🔗 Live Link

Live Demo <!-- https://agenct-ai.vercel.app />

## Features

- ⚡ **Fast dev experience** powered by Vite
- 🌗 **Light/Dark theme toggle** with persisted preference via `localStorage`
- 🖱️ **Custom animated cursor** (dot + trailing outline ring)
- 🧩 **Modular components** — Navbar, Hero, Trusted By, Services, Our Work, Teams, Contact Us, Footer
- 🔔 **Toast notifications** via `react-hot-toast`
- 🎨 **Styled with Tailwind CSS** utility classes

## Tech Stack

- [React](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [react-hot-toast](https://react-hot-toast.com/)
- [ESLint](https://eslint.org/) for linting

## Project Structure

```
├── public/                  # Static assets (favicon, icons)
├── src/
│   ├── assets/               # Images, logos, and icon assets
│   ├── components/           # React components
│   │   ├── ContactUs.jsx
│   │   ├── Footer.jsx
│   │   ├── Hero.jsx
│   │   ├── Navbar.jsx
│   │   ├── OurWork.jsx
│   │   ├── ServiceCard.jsx
│   │   ├── Services.jsx
│   │   ├── Teams.jsx
│   │   ├── ThemeToggleBtn.jsx
│   │   ├── Title.jsx
│   │   └── TrustedBy.jsx
│   ├── App.jsx                # Root component
│   ├── index.css              # Global styles
│   └── main.jsx                # App entry point
├── eslint.config.js
├── index.html
├── package.json
└── vite.config.js
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm (comes bundled with Node.js)

### Installation

1. Clone the repository
   ```bash
   git clone <your-repo-url>
   cd Agency
   ```
2. Install dependencies
   ```bash
   npm install
   ```

### Development

Start the local dev server:

```bash
npm run dev
```

The app will be available at `http://localhost:5173` by default.

### Build

Create a production build:

```bash
npm run build
```

### Preview

Preview the production build locally:

```bash
npm run preview
```

### Lint

Run ESLint checks:

```bash
npm run lint
```

## Sections

- **Navbar** — Navigation bar with theme toggle
- **Hero** — Landing hero section
- **Trusted By** — Logos of trusted clients/partners
- **Services** — Overview of services offered, with individual service cards
- **Our Work** — Portfolio/showcase of past projects
- **Teams** — Team member profiles
- **Contact Us** — Contact form/section
- **Footer** — Site footer

## License

This project is licensed under the MIT License — feel free to use and modify it for your own purposes.
