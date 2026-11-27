# Frontend Design Skill

A reusable AI Agent Skill (`SKILL.md` + structured design references) extracted from a production React, TypeScript, Tailwind CSS, GSAP, Lenis, and Framer Motion codebase.

**Repository:** https://github.com/kavy-borad/frontend-skill

---

## What This Skill Does

`frontend-design` gives AI coding agents a concrete, opinionated design system and implementation playbook for building modern websites, landing pages, SaaS applications, dashboards, and UI components.

Instead of producing generic AI templates, the skill guides agents to apply a cohesive **Swiss-tech architectural** visual language — crisp light canvases, high-contrast deep-navy anchors, electric sky-blue accents, hairline dividers, purposeful motion, and responsive-first execution — while adapting structure and content to each new product.

## Why It Was Created

Most generic UI prompts produce repetitive boxed-card layouts, overused glassmorphism, heavy drop shadows, and conflicting CSS/JS animations. This skill captures a verified production design DNA in [DESIGN-DNA-REPORT.md](DESIGN-DNA-REPORT.md) and distills it into modular, agent-readable references.

---

## Capabilities

- **Visual & Color System:** Crisp `#FFFFFF` / `#F8FAFC` surfaces, `#001F3F` / `#0F172A` navy anchors, `#2f8ecd` sky-blue accents, hairline `1px` borders, and multi-accent differentiation without visual clutter.
- **Typography System:** Tight display hierarchy (`tracking-tight`), bare uppercase eyebrows (no unnecessary pill boxes), `tabular-nums` alignment, one-time `GlitchWord` accents, and ghost-guided `RewriteParagraph` sweeps.
- **Layout & Spacing:** Asymmetric 12-column sticky splits, open 3-column hairline-divided strips (`divide-x` / `divide-y`), CSS `sticky` scroll tracks (avoiding GSAP `pin-spacer` reflows), and consistent section rhythm.
- **Animation & Motion Design:** Synchronized Lenis + GSAP `ScrollTrigger` ticker (`autoRaf: false`), Framer Motion reveals without `transition-all` flicker, pre-hydration SVG/CSS boot loaders, GPU `<g>` SVG reveals, and `prefers-reduced-motion` support.
- **Component & Interaction Design:** Editorial index lists (non-card directories), watermarked borderless info blocks, click-to-select spotlight panels, flush-aligned footer links, and mobile scroll hygiene (auto-hiding floating buttons on mobile scroll).
- **Responsive & Implementation Quality:** Intentional mobile/tablet/desktop adaptations, eager route loading for zero click lag, debounced scroll persistence, and `IntersectionObserver` pausing for off-screen loops.

---

## Repository Contents

```text
frontend-skill/
├── README.md
├── LICENSE
├── SKILL.md
├── DESIGN-DNA-REPORT.md
├── CONTRIBUTING.md
├── references/
│   ├── visual-design-system.md
│   ├── typography-system.md
│   ├── layout-and-spacing.md
│   ├── animation-and-motion.md
│   ├── component-patterns.md
│   ├── interaction-guidelines.md
│   ├── responsive-design.md
│   ├── frontend-implementation.md
│   └── design-quality-checklist.md
├── assets/
│   └── examples/
│       └── example-prompts.md
└── .github/
    └── workflows/
        └── validate-skill.yml
```

---

## Supported AI Coding Agents

This repository follows the open **Agent Skills (`SKILL.md`)** specification. Support and installation paths depend on the specific agent and installer CLI you use, including:

- **Antigravity**
- **Claude Code**
- **Cursor**
- **Codex**

---

## Installation

### Prerequisites

- Node.js 18+ (if using `npx skills`) or `git` for manual installation.

### Option 1: Install via Skills CLI (GitHub)

Install into your current project:

```bash
npx skills add kavy-borad/frontend-skill
```

Install globally across projects (where supported by your agent/installer):

```bash
npx skills add kavy-borad/frontend-skill -g
```

### Option 2: Manual Installation

Clone the repository and copy the skill folder into your agent's skill directory (project-level or global, depending on your agent's convention):

```bash
git clone https://github.com/kavy-borad/frontend-skill.git
```

Typical destination examples (verify your agent's current skill path):
- **Project-local (`.agents/skills/` or agent-specific `.claude/skills/`, `.cursor/skills/`):** copy `frontend-skill/` into `<your-project>/.agents/skills/frontend-design/`
- **Global Antigravity:** copy `frontend-skill/` into `~/.gemini/antigravity/skills/frontend-design/` (Windows: `%USERPROFILE%\.gemini\antigravity\skills\frontend-design\`)

### Troubleshooting

- If your agent does not detect the skill, confirm `SKILL.md` is at the root of the installed skill folder and contains valid YAML frontmatter (`name` and `description`).
- Restart or reload the agent session after adding a global skill.

---

## Usage & Example Prompts

Once installed, ask your AI coding agent to use the `frontend-design` skill when building or refining UI:

- *"Use the `frontend-design` skill to build a SaaS landing page for an AI developer analytics platform."*
- *"Apply `frontend-design` to refactor our FAQ and features grid into hairline-divided editorial sections without boxed cards."*
- *"Use `frontend-design` to add smooth Lenis + GSAP ScrollTrigger choreography while keeping reduced-motion support and zero scroll flicker."*

More examples are available in [assets/examples/example-prompts.md](assets/examples/example-prompts.md).

---

## Updating

If installed via `npx skills`, re-run the install command to pull the latest version from GitHub, or `git pull` inside your cloned copy.

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on editing references, validating links, and submitting pull requests.

## Limitations

- The extracted design tokens and motion patterns originate from a React + TypeScript + Tailwind CSS v4 + GSAP + Lenis + Framer Motion web application; adapt syntax when targeting other stacks (e.g., Vue, Svelte, vanilla CSS).
- Physical low-end mobile frame benchmarks were not recorded during the original extraction.

## License

Released under the [MIT License](LICENSE).
