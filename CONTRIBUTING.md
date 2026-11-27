# Contributing to Frontend Design Skill

Thank you for contributing to `frontend-skill`!

## Getting Started

1. **Fork** the repository on GitHub (`https://github.com/kavy-borad/frontend-skill`).
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/frontend-skill.git
   cd frontend-skill
   ```
3. Create a descriptive branch:
   ```bash
   git checkout -b docs/improve-motion-rules
   ```

## Editing Guidelines

- **`SKILL.md`:** Keep `SKILL.md` concise and agent-readable. Preserve valid YAML frontmatter (`name` and `description`). Place detailed specifications in `references/` rather than bloating `SKILL.md`.
- **`references/*.md`:** Keep guidance concrete, actionable, and free of empty placeholders or duplicated contradictory rules.
- **Links & Paths:** Always use relative Markdown links (e.g., `references/typography-system.md`). Never commit local absolute filesystem paths (such as `C:\Users\...` or `/Users/...`).

## Validation Before Opening a Pull Request

Run the repository checks locally (or verify via GitHub Actions):

- Confirm `SKILL.md` frontmatter contains `name` and `description`.
- Confirm all files referenced in `SKILL.md` exist in `references/`.
- Confirm no local absolute paths, secrets, API keys, or private project code are included.

## Security & Privacy

- Do **not** include `.env` files, API tokens, private business assets, or proprietary source code.
- Report any accidental exposure via GitHub Issues or by removing the commit before opening a PR.
