# AutoWeb

**Describe a website in one sentence. Get a full, editable, multi-section site.**

AutoWeb is an AI website builder. You type what you need ("a landing page for a solar company in Delhi"), it researches the company, writes real marketing copy, and returns a complete page built in sections. You then edit each section, reorder them, preview on desktop, tablet or mobile, and export a single HTML file.

Built with React 18, Vite, Tailwind CSS and the Base44 platform (auth, entities, LLM calls).

---

## Highlights

| | |
|---|---|
| 🧠 **Researched copy** | The first model call researches the brand. The second writes the site with that context, so the copy is about the real company, not filler. |
| 🧱 **Section-based editor** | The page arrives as separate sections. Each one has its own name, HTML and order. |
| ♻️ **Regenerate one section** | Ask for a change ("make the hero darker") and only that section is rewritten. |
| ↔️ **Drag to reorder** | Section order is stored with the project. |
| 💰 **Pricing editor** | Plan names, prices and features are editable fields, not raw HTML. |
| 👀 **Preview modes** | Desktop, tablet and mobile widths. A code view shows the generated HTML. |
| 📤 **Export** | Download the whole site as one self-contained HTML file, or open it in a new tab. |
| 🔐 **Accounts** | Login, register, password reset and a public preview route. |

## Pages

| Route | File | Purpose |
|---|---|---|
| `/` | `src/pages/Home.jsx` | Prompt, generate, edit sections, export |
| `/login`, `/register` | `src/pages/Login.jsx`, `Register.jsx` | Auth with the Base44 client |
| `/forgot-password`, `/reset-password` | `src/pages/ForgotPassword.jsx`, `ResetPassword.jsx` | Password flow |
| `/preview/:id` | `src/pages/PublicPreview.jsx` | Share a saved site |
| `/charioteer/*` | `src/pages/charioteer/` | A separate marketing site for Charioteer (home, about, services, training, research, contact), bundled in the same build |

## How generation works

```mermaid
flowchart LR
    A[Prompt] --> B[Research call<br/>web context + model]
    B --> C[Design call<br/>JSON: title + sections]
    C --> D[Save Generation entity]
    D --> E[Preview + section editor]
    E --> F{Edit?}
    F -- regenerate --> G[One section rewritten]
    F -- reorder / pricing --> H[Entity updated]
    F -- export --> I[Single HTML file]
```

The design prompt enforces a fixed quality bar: sticky blurred navigation, full-height hero with gradient orbs, real Unsplash photos, hover states, generous spacing, and a three-tier pricing block with the middle plan highlighted.

## Data model

| Entity | Fields used |
|---|---|
| `Generation` | `title`, `description` (the prompt), `sections[]`, `section_count` |
| `CollabSession` | Presence: `generation_id`, `user_email`, `user_name`, `active_section`, `color`, `last_seen` |

A section is `{ id, name, html, order }`.

## Run locally

```bash
npm install
cp .env.example .env.local     # then fill in the two values
npm run dev
```

Vite serves the app at `http://localhost:5173`.

### Environment

| Variable | What it is |
|---|---|
| `VITE_BASE44_APP_ID` | Your Base44 app id |
| `VITE_BASE44_APP_BASE_URL` | Your Base44 backend URL |

This started as a Base44 export. The code runs on its own, and it needs a Base44 app with auth, entities and LLM access for the generate step.

### Scripts

```bash
npm run dev        # dev server
npm run build      # production build
npm run preview    # serve the build
npm run lint       # eslint
npm run typecheck  # tsc over jsconfig.json
```

## Project layout

```text
.
├── entities/            # Base44 entity definitions
├── src/
│   ├── api/             # Base44 client
│   ├── components/      # Sidebar, prompt input, preview, toolbar, UI kit
│   ├── hooks/           # shared hooks
│   ├── lib/             # auth context and helpers
│   ├── pages/           # routes
│   └── utils/
├── index.html
├── tailwind.config.js
└── vite.config.js
```

## Limits

- The site is generated **once** per prompt. A full regenerate makes a new project.
- Exported HTML loads Tailwind and fonts from a CDN, so it needs a network.
- The AI needs a Base44 app with LLM access. A local build without `.env.local` shows the UI but cannot generate.

## License

Private project. All rights reserved.
