# Runtime and dependency maintenance

## Build, CI, and deployment

- Run `pnpm run ci` before you commit. It runs lint, type check, production build, and the `pa11y-ci` accessibility check on every built page. No unit or end-to-end test suite exists.
- Set `PUPPETEER_EXECUTABLE_PATH` to an installed Chromium and `PUPPETEER_SKIP_DOWNLOAD=true` to reuse it. CI uses the Chrome setup action's output path and installs dependencies with `--frozen-lockfile`.
- Keep the pnpm versions in `.tool-versions` and `package.json` in sync. GitHub Actions reads the Node and pnpm versions from `.tool-versions`.
- Node.js 26.15.1 or later is required: earlier 26.x releases have [a critical `JSON.parse()` vulnerability (CVE-2026-143945)](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability). The site is static, so Node runs only at build time.
- Without `HARDCOVER_TOKEN`, the build uses a local book fixture.
- The Astro build produces static files for Vercel. `vercel.json` does not pin Node. Check the Vercel project runtime and package manager before deployment; local CI does not verify these settings or the live Hardcover integration.

## Audit and temporary pins

`pnpm audit` reports no known vulnerabilities. GitHub returned HTTP 403 because Dependabot alerts are disabled. Checked 2026-12-17.

- Override `css-what@8.1.0`. Astro's SVGO path and Pa11y's Cheerio path request older ranges (`7.0.0`, `6.2.2`). The override fixes [GHSA-4x64-245j-54h4](https://github.com/advisories/GHSA-4x64-245j-54h4), [GHSA-2xp8-p559-r942](https://github.com/advisories/GHSA-2xp8-p559-r942), and [GHSA-9j36-46c5-8qff](https://github.com/advisories/GHSA-9j36-46c5-8qff). Build and Pa11y pass with it. Remove it when SVGO and Cheerio accept `css-what@>=8.1.0`. Checked 2026-12-17.
- Override `glob@14.0.6`. Pa11y CI uses `glob@7.2.3` through `globby@7.1.1`, which does not accept the patch for [the glob advisory](https://github.com/advisories/GHSA-c6wh-w8c3-cv3g). Globby only calls `glob.sync` in the Pa11y CI path, which glob 14 still exports. Remove it when Pa11y CI updates Globby. Checked 2026-12-17.
- Override `@tailwindcss/typography>postcss-selector-parser@6.1.6`. Removing it restores the vulnerable `6.0.10` ([selector parser advisory](https://github.com/advisories/GHSA-rj75-hqrm-r3gf)). Remove it when typography uses a patched version. Checked 2026-12-17.
- Astro pins `get-tsconfig@5.0.0-beta.7`. No stable v5 exists (latest stable is 4.14.7). Recheck when Astro changes the pin. Checked 2026-12-17.
- Pa11y CI `5.0.0` accepts Puppeteer 25, not 26. Recheck when Pa11y CI expands its Puppeteer range or Puppeteer updates the Chrome BiDi pin. Checked 2026-12-17.
