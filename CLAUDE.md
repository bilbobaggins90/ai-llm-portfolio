# CLAUDE.md — AI Assistant Guide for ai-llm-portfolio

This file provides context for AI coding assistants (Claude, Copilot, etc.) working on this repository.

---

## Project Overview

This is an **AI/LLM portfolio website** built with Next.js 14 (App Router) and TypeScript. It showcases AI/ML projects through an interactive, responsive portfolio, including a live in-browser demo of a fine-tuned README generator model.

The repo has two distinct parts:

| Part | Location | Stack |
|------|----------|-------|
| Portfolio website | `src/` | Next.js 14, React 18, TypeScript, Tailwind CSS |
| ML subproject | `projects/code-readme-writer/` | Python, PyTorch, HuggingFace, Gradio |

---

## Repository Structure

```
ai-llm-portfolio/
├── src/
│   ├── app/
│   │   ├── layout.tsx              # Root layout (metadata, fonts)
│   │   ├── page.tsx                # Home page (composes Navbar, Hero, ProjectsGrid, Footer)
│   │   ├── globals.css             # Tailwind directives + CSS variables
│   │   └── demo/
│   │       └── readme-writer/
│   │           └── page.tsx        # Interactive demo: before/after comparison, markdown render
│   ├── components/
│   │   ├── Navbar.tsx              # Sticky nav, mobile menu, smooth scroll
│   │   ├── Hero.tsx                # Hero section with CTAs
│   │   ├── ProjectCard.tsx         # Reusable project card (title, stack, links)
│   │   ├── ProjectsGrid.tsx        # 3-column responsive grid of ProjectCards
│   │   └── Footer.tsx              # Dark footer, social links, copyright
│   ├── data/
│   │   ├── projects.ts             # Array of 8 AI/LLM project definitions
│   │   └── readme-demo-examples.ts # Demo input/output examples for the README writer
│   └── types/
│       └── project.ts              # Project interface definition
├── projects/
│   └── code-readme-writer/
│       ├── app.py                  # Gradio web demo
│       ├── requirements.txt        # Python dependencies
│       ├── configs/
│       │   └── training_config.yaml
│       ├── scripts/
│       │   ├── prepare_data.py     # Collects GitHub repo-README pairs
│       │   ├── train.py            # SFT + QLoRA training
│       │   ├── inference.py        # README generation from repo
│       │   └── evaluate.py         # ROUGE + structural metrics
│       ├── notebooks/
│       │   └── train_colab.ipynb   # Full pipeline for Google Colab
│       └── examples/
│           └── before_after_showcase.md
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── next.config.mjs
├── postcss.config.mjs
└── README.md
```

---

## Development Commands

### Frontend (Next.js)

```bash
npm run dev      # Start dev server at http://localhost:3000
npm run build    # Production build
npm start        # Run production server
npm run lint     # ESLint via Next.js built-in linting
```

**Package manager**: npm (use `npm`, not `yarn` or `pnpm` — `package-lock.json` is committed).

### Python ML Subproject

```bash
cd projects/code-readme-writer
pip install -r requirements.txt

python scripts/prepare_data.py   # Collect training data from GitHub
python scripts/train.py          # Fine-tune TinyLlama with QLoRA
python scripts/inference.py      # Generate README for a repo
python scripts/evaluate.py       # Compute ROUGE + structural metrics
python app.py                    # Launch Gradio demo locally
```

---

## Key Conventions

### TypeScript / React

- **Strict mode enabled** — all TypeScript files must pass `strict: true`. No `any` types without justification.
- **Path alias**: Use `@/` for imports from `src/`. Example: `import { Project } from '@/types/project'`
- **`'use client'` directive**: Required on any component using `useState`, `useEffect`, browser APIs, or event handlers. Server components are the default in the App Router.
- **Component naming**: PascalCase for files and exports (`ProjectCard.tsx`, `export default function ProjectCard`).
- **Props typing**: Define interfaces inline or in `src/types/` for shared types. Always type component props explicitly.

### Styling

- **Tailwind CSS only** — no CSS-in-JS, no inline `style` props unless absolutely necessary.
- **Responsive breakpoints**: Use `sm:` (640px), `md:` (768px), `lg:` (1024px) as needed. Default styles are mobile-first.
- **Color palette**:
  - Primary accent: `blue-600` / `blue-700`
  - Backgrounds: `gray-50`, `white`, `gray-900` (dark footer)
  - Text: `gray-900` (primary), `gray-600` (secondary), `gray-400` (muted)
- **Glassmorphism nav**: `bg-white/90 backdrop-blur-sm` pattern is established — maintain it.
- **CSS variables** for theme: `--background` and `--foreground` are defined in `globals.css`.

### Data & Content

- **Project data lives in `src/data/projects.ts`** — add or modify projects there. Do not hard-code project content in components.
- **Project type is `Project`** (defined in `src/types/project.ts`). All project entries must conform to this interface.
- **Demo examples live in `src/data/readme-demo-examples.ts`** — update there when adding new demo cases.

### Accessibility

- External links must include `rel="noopener noreferrer"` and `target="_blank"`.
- Icon-only links need an `aria-label`.
- Maintain semantic HTML (use `<nav>`, `<section>`, `<footer>` appropriately).

---

## Architecture Notes

### Next.js App Router

- All routes are under `src/app/`. The home page is `src/app/page.tsx`.
- The demo lives at `/demo/readme-writer` → `src/app/demo/readme-writer/page.tsx`.
- Layout wraps all pages via `src/app/layout.tsx`.
- Components that need client-side interactivity must use `'use client'`.

### Project Interface

```typescript
// src/types/project.ts
export interface Project {
  id: string
  title: string
  description: string
  techStack: string[]
  githubUrl?: string   // External GitHub link
  demoUrl?: string     // Internal path ('/demo/readme-writer') or external URL
  image?: string
}
```

`demoUrl` starting with `/` is treated as an internal Next.js route; anything else opens externally.

### Demo Page Pattern (`src/app/demo/readme-writer/page.tsx`)

The demo page follows this pattern:
- `'use client'` — fully interactive
- `useState` for selected example, active tab, raw/rendered toggle
- Structured into sections: example selector → before/after comparison → metrics → training details → architecture diagram
- `MarkdownPreview` renders markdown to HTML client-side using basic regex transforms (no external markdown library)

### ML Subproject (`projects/code-readme-writer/`)

- **Model**: TinyLlama-1.1B-Chat-v1.0 (small enough for free Colab T4 GPU)
- **Method**: Supervised Fine-Tuning (SFT) with QLoRA (4-bit quantization via bitsandbytes)
- **LoRA config**: r=16, alpha=32, targets q/k/v/o/gate/up/down projections
- **Training**: 3 epochs, batch size 4, gradient accumulation 4, lr=2e-4, cosine scheduler
- **Data format**: Chat template with `<|system|>`, `<|user|>`, `<|assistant|>` tokens
- **Prompt template** is defined in `configs/training_config.yaml` — keep in sync with `inference.py`

---

## Adding a New Project

1. Add an entry to the `projects` array in `src/data/projects.ts` following the `Project` interface.
2. If the project has an interactive demo, create a new route under `src/app/demo/<project-name>/page.tsx`.
3. Add demo examples to `src/data/readme-demo-examples.ts` if applicable.
4. Update `demoUrl` in `projects.ts` to point to the new route.

---

## What Does Not Exist (Yet)

- **No tests** — there is no test suite. Jest/Vitest has not been configured. Do not assume tests exist.
- **No CI/CD** — no `.github/workflows/`. Deployment is manual via Vercel.
- **No API routes** — this is a fully static/client-rendered frontend. No `src/app/api/` exists.
- **No state management** — no Redux, Zustand, or Context. Use local `useState` for component-level state.
- **No external markdown library** — the demo page uses a hand-rolled regex renderer. If full markdown support is needed, add `react-markdown` or `marked`.

---

## Deployment

- **Platform**: Vercel (primary). `next build` output is deployed automatically on push to the main branch.
- **Static export**: Not configured. The site uses SSR defaults.
- **Environment variables**: None required for the portfolio site itself. The ML subproject may use `WANDB_API_KEY` and `HF_TOKEN` locally.

---

## Common Tasks

### Update personal info / social links
Edit `src/components/Footer.tsx` — social links (GitHub, LinkedIn, Twitter, Email) are hardcoded there.

### Change the hero headline or description
Edit `src/components/Hero.tsx`.

### Modify navigation links
Edit `src/components/Navbar.tsx` — the `navLinks` array controls scroll targets.

### Add a tech stack badge style
Tech stack badges use `bg-blue-100 text-blue-800` in `ProjectCard.tsx`. Add new color variants there if needed.

### Update training config for ML project
Edit `projects/code-readme-writer/configs/training_config.yaml`. Keep the prompt template in sync with `scripts/inference.py`.
