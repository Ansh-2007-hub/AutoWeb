<div align="center">
  <img src=".github/assets/banner.png" alt="AutoWeb banner" width="100%" />
</div>

<h1 align="center">AutoWeb</h1>

<p align="center"><b>Describe a website in one sentence. Get a complete, editable, multi-section site.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=20232A" alt="React 18" />
  <img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" alt="Vite 5" />
  <img src="https://img.shields.io/badge/Tailwind-CSS-38BDF8?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Backend-Base44-6C47FF" alt="Base44" />
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#data-model">Data model</a> ·
  <a href="#limits">Limits</a>
</p>

---

AutoWeb turns a prompt like *"a landing page for a solar company in Delhi"* into a finished page. It researches the brand, writes real marketing copy, and returns the site as separate sections. You then edit each section, reorder them, preview at three widths, and export one self-contained HTML file.

It is not a template gallery. Every run writes new copy for the company in the prompt.

## At a glance

| | |
|---|---|
| **Type** | AI website builder, single-page app |
| **Frontend** | React 18, Vite, Tailwind CSS, Radix UI |
| **Backend** | Base44 (auth, entities, LLM calls) |
| **Output** | JSON sections, live preview, one HTML file |

## Highlights

| Feature | Detail |
|---|---|
| **Researched copy** | The first model call researches the brand. The second writes the page with that context. |
| **Section-based editor** | Each section has its own name, HTML and order. Edit one without touching the rest. |
| **Regenerate one section** | Ask for a change ("make the hero darker") and only that section is rewritten. |
| **Drag to reorder** | Section order is stored with the project. |
| **Pricing editor** | Plan names, prices and features are fields, not raw HTML. |
| **Preview modes** | Desktop, tablet and mobile widths, plus a code view of the generated HTML. |
| **Export** | Download the whole site as one HTML file, or open it in a new tab. |
| **Accounts** | Login, register, password reset, and a public preview route to share a saved site. |

## How it works

```mermaid
flowchart LR
    A[Prompt] --> B[Research call<br/>web context + model]
    B --> C[Design call<br/>JSON: title + sections]
    C --> D[Save Generation]
    D --> E[Preview + section editor]
    E --> F{Edit?}
    F -- regenerate --> G[One section rewritten]
    F -- reorder / pricing --> H[Update entity]
    F -- export --> I[Single HTML file]
```

The design prompt sets a fixed quality bar: sticky blurred navigation, a full-height hero with gradient orbs, real Unsplash photos, hover states, generous spacing, and a three-tier pricing block with the middle plan highlighted.

## Quick start

```bash
npm install
cp .env.example .env.local     # fill in the two values
npm run dev
```

Vite serves the app at `http://localhost:5173`.

| Script | Job |
|---|---|
| `npm run dev` | Dev server |
| `npm run build` | Production build |
| `npm run preview` | Serve the build |
| `npm run lint` | ESLint |
| `npm run typecheck` | `tsc` over `jsconfig.json` |

## Configuration

| Variable | What it is |
|---|---|
| `VITE_BASE44_APP_ID` | Your Base44 app id |
| `VITE_BASE44_APP_BASE_URL` | Your Base44 backend URL |

This started as a Base44 export. The UI runs on its own, but the generate step needs a Base44 app with auth, entities and LLM access.

## Data model

| Entity | Fields |
|---|---|
| `Generation` | `title`, `description` (the prompt), `sections[]`, `section_count` |
| `CollabSession` | Presence: `generation_id`, `user_email`, `user_name`, `active_section`, `color`, `last_seen` |

A section is `{ id, name, html, order }`.

## Pages

| Route | File | Purpose |
|---|---|---|
| `/` | `src/pages/Home.jsx` | Prompt, generate, edit, export |
| `/login`, `/register` | `src/pages/Login.jsx`, `Register.jsx` | Auth through the Base44 client |
| `/forgot-password`, `/reset-password` | `src/pages/ForgotPassword.jsx`, `ResetPassword.jsx` | Password flow |
| `/preview/:id` | `src/pages/PublicPreview.jsx` | Share a saved site |
| `/charioteer/*` | `src/pages/charioteer/` | A separate marketing site bundled in the same build |

## Project structure

```text
.
├── entities/            # Base44 entity definitions
├── src/
│   ├── api/             # Base44 client
│   ├── components/      # sidebar, prompt input, preview, toolbar, UI kit
│   ├── hooks/
│   ├── lib/             # auth context and helpers
│   ├── pages/           # routes
│   └── utils/
├── index.html
├── tailwind.config.js
└── vite.config.js
```

## Limits

- One generation per prompt. A full regenerate makes a new project.
- Exported HTML loads Tailwind and fonts from a CDN, so it needs a network.
- Without `.env.local` the UI renders but cannot generate.

## License

Private project. All rights reserved.
