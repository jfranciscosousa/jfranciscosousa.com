# Runtime and dependency maintenance

## Build, CI, and deployment

- Run `pnpm run ci` before you commit. It runs lint, type check, production build, and the `pa11y-ci` accessibility check on every built page. No unit or end-to-end test suite exists.
- Set `PUPPETEER_EXECUTABLE_PATH` to an installed Chromium and `PUPPETEER_SKIP_DOWNLOAD=true` to reuse it. CI uses the Chrome setup action's output path and installs dependencies with `--frozen-lockfile`.
- Keep the pnpm versions in `.tool-versions` and `package.json` in sync. GitHub Actions reads the Node and pnpm versions from `.tool-versions`.
- Without `HARDCOVER_TOKEN`, the build uses a local book fixture.
- The Astro build produces static files for Vercel. `vercel.json` does not pin Node. Check the Vercel project runtime and package manager before deployment; local CI does not verify these settings or the live Hardcover integration.

## Audit and temporary pins

The full pnpm audit reports 26 findings. The production dependency audit reports 25. All are transitive and affect tooling, not the deployed static pages. GitHub returned HTTP 403 because Dependabot alerts are disabled. Checked 2026-12-10.

- `node-gyp@13.1.0` resolves `tar@7.5.24` for native builds. It fixes [the tar PAX size validation advisory](https://github.com/advisories/GHSA-ph3c-p786-j4rp), but 22 findings remain, including [a finding fixed in tar 8.0.2](https://github.com/advisories/GHSA-7c32-79xj-j3jp). `node-gyp@13.2.0` accepts patched `tar@^8.0.2`. Update after it clears the five-day release-age policy on 2026-12-14 at 06:56 UTC. Checked 2026-12-10.
- Astro's SVGO path uses `css-what@7.0.0` during builds. Pa11y's Cheerio path uses `6.2.2` during accessibility checks. Neither path accepts `8.1.0`, which fixes [GHSA-4x64-245j-54h4](https://github.com/advisories/GHSA-4x64-245j-54h4), [GHSA-2xp8-p559-r942](https://github.com/advisories/GHSA-2xp8-p559-r942), and [GHSA-9j36-46c5-8qff](https://github.com/advisories/GHSA-9j36-46c5-8qff). Recheck when SVGO and Cheerio adopt patched selector dependencies. Checked 2026-12-10.
- Pa11y CI uses `glob@7.2.3` through `globby@7.1.1`. Globby's range does not accept the patch for [the glob advisory](https://github.com/advisories/GHSA-c6wh-w8c3-cv3g). Recheck when Pa11y CI updates Globby. Checked 2026-12-10.
- Keep the `@tailwindcss/typography` override to `postcss-selector-parser@6.1.6`. Removing it restores the vulnerable `6.0.10` ([selector parser advisory](https://github.com/advisories/GHSA-rj75-hqrm-r3gf)). Remove the override when typography uses a patched version. Checked 2026-12-10.
- Astro `7.4.14`, `@astrojs/markdown-remark@7.3.10`, `@astrojs/mdx@8.1.6`, and transitive Vite `8.4.1` stay on the latest versions that pass the five-day release-age policy. Recheck Vite `8.4.2` on 2026-12-13 UTC. Recheck Astro `7.5.0`, Markdown Remark `7.4.0`, and MDX `8.2.0` on 2026-12-15 UTC. Checked 2026-12-10.
- Astro pins `get-tsconfig@5.0.0-beta.6`. Astro `7.5.0` still pins it, so it does not select `5.0.0-beta.7`. There is no stable v5. Recheck when Astro changes the pin. Checked 2026-12-10.
- Pa11y CI `5.0.0` accepts Puppeteer 25, not 26. Puppeteer `25.19.0` and `26.1.0` both pin `chromium-bidi@157.0.8090-0`. Recheck when Pa11y CI expands its Puppeteer range or Puppeteer updates the Chrome BiDi pin. Checked 2026-12-10.
