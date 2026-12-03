<div align="center">

# OpenAdmin

**Modern, Responsive Multi-Page Admin & Dashboard HTML Template**

[![Live Demo](https://img.shields.io/badge/Live_Preview-openadmin-0AB39C?style=for-the-badge&logo=githubpages&logoColor=white)](https://shadin403.github.io/openadmin/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Shadin403%2Fopenadmin-181717?style=for-the-badge&logo=github)](https://github.com/Shadin403/openadmin)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Bootstrap 5](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![SPA Ready](https://img.shields.io/badge/React_%2F_Vue-Ready-0AB39C?style=for-the-badge)](https://github.com/Shadin403/openadmin-skills)

### [Live Preview: https://shadin403.github.io/openadmin/](https://shadin403.github.io/openadmin/)

</div>

---

## Overview

**OpenAdmin** is a full-featured, responsive admin dashboard and web application template built with clean HTML5, CSS3, Bootstrap 5, and modular JavaScript plugins. It includes **190+ pre-built pages** covering analytics, CRM, e-commerce, crypto, projects, NFT, jobs, authentication, charts, tables, forms, and UI components—ready to use statically or convert into a **React** or **Vue 3** single-page application.

---

## Key Features

- **7+ Dashboard Variants:** Main Dashboard (`index.html`), Analytics, CRM, Crypto, Projects, NFT, and Job Portal.
- **Complete App Suite:** Calendar, Chat, Mailbox, File Manager, To-Do, API Keys, Invoices, Tickets, Projects, Tasks (Kanban & List), E-Commerce (Products, Cart, Checkout, Orders, Customers, Sellers), CRM, and Crypto.
- **Multiple Layout Modes:** Vertical, Horizontal (`layouts-horizontal.html`), Detached (`layouts-detached.html`), Two-Column (`layouts-two-column.html`), and Vertical Hovered (`layouts-vertical-hovered.html`).
- **Rich Data Visualization & Maps:** ApexCharts, Chart.js, ECharts, Google Maps, Leaflet, and Vector Maps.
- **Full UI & Form Toolkit:** Modals, Offcanvas, SweetAlerts, Swiper, Tour, Select2, Flatpickr, DataTables, Grid.js, List.js, Form Wizard, and Validation.
- **6 Icon Libraries:** RemixIcon, Boxicons, Material Design Icons, Feather Icons, Line Awesome, and Crypto Icons.
- **Authentication & Utility Pages:** Sign In, Sign Up, Password Reset/Change, Lock Screen, Two-Step Verification, 404/500, Maintenance, Coming Soon, Pricing, Timeline, and FAQs.

---

## Project Structure

```text
openadmin/
├── index.html                  # Main admin dashboard
├── dashboard-*.html            # Analytics, CRM, Crypto, Projects, NFT, Job dashboards
├── apps-*.html                 # Built-in application pages
├── auth-*.html                 # Authentication & error pages
├── charts-*.html               # ApexCharts, Chart.js, ECharts demos
├── forms-*.html                # Form elements, editors, wizards, validation
├── tables-*.html               # Basic, DataTables, Grid.js, List.js
├── ui-*.html                   # Bootstrap & custom UI components
├── advance-ui-*.html           # SweetAlerts, Swiper, Tour, Scrollbar, Nestable
├── layouts-*.html              # Layout variations
├── icons-*.html                # Icon reference pages
├── maps-*.html                 # Google, Leaflet, Vector maps
├── pages-*.html                # Profile, Settings, Pricing, FAQ, Team, Timeline
├── landing.html                # Main landing page (plus job-landing, nft-landing)
└── assets/
    ├── css/                    # bootstrap.min.css, app.min.css, icons.min.css, custom.min.css
    ├── fonts/                  # Icon & UI webfont files
    ├── images/                 # Flags, client logos, UI graphics
    ├── js/                     # App scripts & page-specific *.init.js modules
    └── libs/                   # Vendor libraries (ApexCharts, Bootstrap, Swiper, etc.)
```

---

## Quick Start

Clone the repository and serve it locally with any static HTTP server:

```bash
git clone https://github.com/Shadin403/openadmin.git
cd openadmin
```

### Option 1: Node.js (`serve`)
```bash
npx serve .
```

### Option 2: Python
```bash
python -m http.server 8080
```

Then open `http://localhost:8080` (or the URL shown in your terminal).

> **Note:** For Leaflet Mapbox layers in `assets/js/pages/leaflet-map.init.js`, replace `YOUR_MAPBOX_ACCESS_TOKEN` with your own Mapbox public token if you use Mapbox tile layers.

---

## Convert to React or Vue 3 (AI-Assisted)

Want to convert this entire HTML template into a production **React** or **Vue 3** SPA using your AI coding agent?

Use the companion **[OpenAdmin Skills](https://github.com/Shadin403/openadmin-skills)** repository (`html-to-spa-converter`), which gives your agent a structured 5-phase conversion pipeline:

1. **Inventory & Route Mapping** — Groups pages into `MainLayout`, `AuthLayout`, and `LandingLayout`.
2. **Vite + Asset Setup** — Configures CSS load order and `/assets/` resolution for nested routes.
3. **Layout & Navigation Extraction** — Extracts `Sidebar`, `Topbar`, `Footer`, and reactive theme toggles.
4. **Page & Plugin Conversion** — Converts HTML to JSX/Vue SFCs with proper `useEffect` / `onMounted` cleanup for charts and sliders.
5. **Build & Runtime Verification** — Ensures zero console errors, zero 404s, and clean navigation.
