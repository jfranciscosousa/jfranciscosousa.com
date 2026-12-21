# jfranciscosousa.com

Personal website built with Astro and Tailwind CSS.

- Use `mise` to manage development tools.
- Add blog posts in `src/content/blog/`.
- Do not edit generated directories: `.astro/`, `dist/`, or `node_modules/`.
- Keep secrets in `.env`. Never commit them.
- For UI work, follow `.agents/skills/frontend-design/SKILL.md`.
- Preserve the existing visual language. Use semantic, accessible HTML and responsive layouts.

[Runtime and dependency maintenance](docs/maintenance.md)

## TypeScript checks

Always run `tsrs` with `--fast`. The package scripts already do this. If you run `tsrs` directly, add `--fast`. If a result looks wrong, compare with `--fast false`.
