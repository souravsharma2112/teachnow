# Teach Now Frontend

Frontend web application for **Teach Now** — an education job portal, teaching resources platform, and resume builder built with **Next.js 15 (App Router)**, **React 19**, **TypeScript**, and **Tailwind CSS v4**.

---

## Tech Stack

- **Framework:** [Next.js 15.5.31](https://nextjs.org/) (App Router, Turbopack in dev)
- **Language:** [TypeScript 5](https://www.typescriptlang.org/) (`strict` mode)
- **UI & Styling:** [React 19](https://react.dev/), [Tailwind CSS v4](https://tailwindcss.com/), CSS Modules, custom `Satoshi` & `FontAwesome` fonts, Google Fonts (`Geist`, `Geist Mono`, `DM Sans`, `Poppins`)
- **Forms & Validation:** `react-hook-form`, `@hookform/resolvers`, `yup`
- **State Management:** `@reduxjs/toolkit`, `react-redux`, `redux`
- **UI Components & Utilities:** `swiper`, `embla-carousel-react`, `react-select`, `react-icons`, `html-react-parser`, `isomorphic-dompurify` / `dompurify`
- **Linting:** ESLint 9 (`next/core-web-vitals`, `next/typescript`)

---

## Features & Routes

The application is organized into route groups under `src/app/`:

### Public Pages (`src/app/(public)`)
Wrapped with the global `Header` (including `LoginModal`) and `Footer`:

- **`/`** — Home landing page featuring hero search, popular job categories, top employers, job seeker CTA, featured jobs, employer hiring section, and career resource tips.
- **`/jobs`** — Job listings directory with search, filtering (`JobsFilter`), listing cards, and URL-based pagination (`?page=`).
- **`/jobs/[jobID]`** — Job detail view displaying company header, job overview sidebar, and full job description.
- **`/teaching-resources`** — Teaching resources catalog with toolbar and resource grid.
- **`/teaching-resources/[resourceID]`** — Resource detail page with description and related resources.
- **`/pricing`** — Tailored pricing plans carousel and FAQ accordion.
- **`/about`** & **`/contact-us`** — Informational route placeholders.

### Protected / Dashboard Pages (`src/app/(protected)`)
Wrapped with `DashboardClient` (responsive sidebar navigation and dashboard header):

- **Job Seeker Dashboard (`src/app/(protected)/(job-seeker)/dashboard`)**
  - **`/dashboard`** — Job seeker dashboard overview.
  - **`/dashboard/profile`** — Multi-step profile editor (`Personal Info`, `Profile Info`, `Education Details`, `Work Experience Details`, `Social Media Profile`, `Contact Info`).
  - **`/dashboard/resume-builder`** — Resume template selection gallery.
  - **`/dashboard/resume-builder/template/[id]`** — Interactive multi-step resume builder with `react-hook-form` + `yup` validation, progress bar, and live resume preview (`ResumeTemplate`, `ResumeTemplate2`, `ResumeTemplate3`).
- **Employer Dashboard (`src/app/(protected)/employer/dashboard`)**
  - **`/employer/dashboard`** — Employer dashboard overview.

---

## Project Structure

```text
├── public/                     # Static assets (fonts, images, resume previews)
├── src/
│   ├── app/
│   │   ├── (protected)/        # Authenticated dashboard layouts & pages
│   │   │   ├── (job-seeker)/   # Job seeker dashboard, profile & resume builder
│   │   │   └── employer/       # Employer dashboard
│   │   ├── (public)/           # Public-facing pages (home, jobs, resources, pricing, etc.)
│   │   ├── fonts/              # Local Satoshi & FontAwesome stylesheets
│   │   ├── globals.css         # Global CSS variables, Tailwind import & shared styles
│   │   ├── layout.tsx          # Root layout and font configuration
│   │   └── not-found.tsx       # Root 404 page
│   ├── components/
│   │   ├── common/             # Shared domain components (SearchBox, FeaturedJobBox, HeroSection, etc.)
│   │   ├── inputComponent/     # Reusable form controls & field wrappers
│   │   ├── layout/             # Header, Footer, DashboardClient, Carousels, Accordions
│   │   ├── modal/              # Modals (LoginModal)
│   │   └── ui/                 # Base UI primitives (Button, Container, Pagination, ProgressBar, etc.)
│   ├── seo/                    # SEO metadata helpers (getHomeMetaData.ts)
│   └── utils/                  # Helper functions and filter query builders
├── eslint.config.mjs           # ESLint configuration
├── next.config.ts              # Next.js configuration (allowed image domains)
├── package.json                # Dependencies and npm scripts
└── tsconfig.json               # TypeScript configuration (@/* -> ./src/*)
```

---

## Getting Started

### Prerequisites

- **Node.js** 20+ (matching `@types/node` `^20`)
- **npm** (or `yarn` / `pnpm` / `bun`)

### Installation

```bash
npm install
```

### Running the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Next.js development server with Turbopack |
| `npm run build` | Creates an optimized production build |
| `npm run start` | Starts the production server |
| `npm run lint` | Runs ESLint across the codebase |

---

## Configuration Notes

- **Remote Images (`next.config.ts`):** Configured to allow images from `assets.td.org`, `plus.unsplash.com`, and `images.pexels.com`.
- **Path Aliases (`tsconfig.json`):** `@/*` resolves to `./src/*`.
- **SEO Metadata (`src/seo/getHomeMetaData.ts`):** Contains metadata helper logic (currently commented out in `src/app/(public)/(home)/page.tsx`) fetching from `https://api.teachnow.ai/seo/home` with static fallbacks.
