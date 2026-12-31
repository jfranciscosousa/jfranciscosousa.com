# Runtime and dependency maintenance

## Build, CI, and deployment

- Run `pnpm run ci` before you commit. It runs lint, type check, production build, and the `pa11y-ci` accessibility check on every built page. No unit or end-to-end test suite exists.
- Set `PUPPETEER_EXECUTABLE_PATH` to an installed Chromium and `PUPPETEER_SKIP_DOWNLOAD=true` to reuse it. CI uses the Chrome setup action's output path and installs dependencies with `--frozen-lockfile`.
- Keep the pnpm versions in `.tool-versions` and `package.json` in sync. GitHub Actions reads the Node and pnpm versions from `.tool-versions`.
- Node.js 26.15.1 or later is required: earlier 26.x releases have [a critical `JSON.parse()` vulnerability (CVE-2026-143945)](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability). The site is static, so Node runs only at build time.
- Without `HARDCOVER_TOKEN`, the build uses a local book fixture.
- Vercel selects Node.js `26.x` from `package.json` (`engines.node`) for the static Astro build. Recorded 2026-12-18.

## Audit and temporary pins

`pnpm audit` reports no known vulnerabilities. GitHub returned HTTP 403 because Dependabot alerts are disabled. Checked 2026-12-31.

- Override `css-what@8.1.0`. Astro's SVGO path and Pa11y's Cheerio path request older ranges (`7.0.0`, `6.2.2`). The override fixes [GHSA-4x64-245j-54h4](https://github.com/advisories/GHSA-4x64-245j-54h4), [GHSA-2xp8-p559-r942](https://github.com/advisories/GHSA-2xp8-p559-r942), and [GHSA-9j36-46c5-8qff](https://github.com/advisories/GHSA-9j36-46c5-8qff). Build and Pa11y pass with it. Remove it when SVGO and Cheerio accept `css-what@>=8.1.0`. Checked 2026-12-31.
- Override `glob@15.0.15`. Pa11y CI uses `globby@7.1.1`, which requests `glob@7.2.3`. Globby only calls `glob.sync` and `glob.hasMagic`, which glob 15 still exports. The override fixes [GHSA-c2rc-mfgr-7g6v](https://github.com/advisories/GHSA-c2rc-mfgr-7g6v), [GHSA-hp5p-9wvv-f553](https://github.com/advisories/GHSA-hp5p-9wvv-f553), [GHSA-ph72-6qx5-m2gq](https://github.com/advisories/GHSA-ph72-6qx5-m2gq), and [GHSA-w4g8-mp59-hhc3](https://github.com/advisories/GHSA-w4g8-mp59-hhc3). Build and Pa11y pass with it. Remove it when Pa11y CI updates `globby`. Checked 2026-12-31.
- Override `domutils@4.1.2`. Astro's SVGO path (`css-select@6.0.0`) and Pa11y's Cheerio path request `domutils@3.2.2`. The override fixes [GHSA-42h4-gpjh-8xhf](https://github.com/advisories/GHSA-42h4-gpjh-8xhf), [GHSA-67qx-9g9r-35qr](https://github.com/advisories/GHSA-67qx-9g9r-35qr), [GHSA-qx47-vpjg-465w](https://github.com/advisories/GHSA-qx47-vpjg-465w), [GHSA-f3vc-4w2g-4762](https://github.com/advisories/GHSA-f3vc-4w2g-4762), [GHSA-5pwf-qwq7-cwxj](https://github.com/advisories/GHSA-5pwf-qwq7-cwxj), and [GHSA-pvqx-4ghw-x6gp](https://github.com/advisories/GHSA-pvqx-4ghw-x6gp). Build and Pa11y pass with it. Remove it when SVGO and Cheerio accept `domutils@>=4.1.0`. Checked 2026-12-31.
- Override `parse5@8.1.1`. Pa11y's `cheerio@1.2.0` requests `parse5@^7.3.0`. The override fixes [GHSA-wp8c-jm64-5g84](https://github.com/advisories/GHSA-wp8c-jm64-5g84). Build and Pa11y pass with it. Remove it when Cheerio accepts `parse5@>=8.1.1`. Checked 2026-12-31.
- Override `tar@8.2.2`. `node-gyp@13.2.0` requests `tar@^8.0.2`. The override fixes [GHSA-4fq2-59rh-c7cw](https://github.com/advisories/GHSA-4fq2-59rh-c7cw), [GHSA-q375-c72j-q2hj](https://github.com/advisories/GHSA-q375-c72j-q2hj), and [GHSA-h4px-73qx-fmc4](https://github.com/advisories/GHSA-h4px-73qx-fmc4). `minimumReleaseAgeExclude` lists `tar@8.2.2` because it was published on 2026-12-27. Remove that exclusion on 2027-01-01, when the package is five days old. Remove the override when the lockfile resolves `tar@>=8.2.2` without it. Checked 2026-12-31.
- Override `ws@8.23.4`. Pa11y's `puppeteer-core@25.19.0` requests `ws@^8.23.0`. The override fixes [GHSA-8862-65x6-997w](https://github.com/advisories/GHSA-8862-65x6-997w) and [GHSA-25qv-j4h4-x525](https://github.com/advisories/GHSA-25qv-j4h4-x525). Remove it when Puppeteer and the lockfile resolve `ws@>=8.23.4` without it. Checked 2026-12-31.
- Override `@tailwindcss/typography>postcss-selector-parser@6.1.6`. Removing it restores the vulnerable `6.0.10` ([selector parser advisory](https://github.com/advisories/GHSA-rj75-hqrm-r3gf)). Remove it when typography uses a patched version. Checked 2026-12-31.
- `tsrs` is `^7.1.0`; the lockfile uses `7.1.0`. Latest stable `7.1.1` was published on 2026-12-31 and is held back by `minimumReleaseAge` until 2027-01-05. Checked 2026-12-31.
- Astro pins `get-tsconfig@5.0.0-beta.7`. No stable v5 exists (latest stable is 4.14.8). Recheck when Astro changes the pin. Checked 2026-12-31.
- Pa11y CI `5.0.0` accepts Puppeteer 25, not 26. Recheck when Pa11y CI expands its Puppeteer range or Puppeteer updates the Chrome BiDi pin. Checked 2026-12-31.
