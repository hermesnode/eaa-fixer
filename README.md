# EAA-Fixer

**Scan a website for European Accessibility Act (EAA) / WCAG 2.1 AA issues and get copy-pasteable code fixes — not just a list of complaints.**

EAA-Fixer drives headless Chromium with Playwright, runs axe-core, then turns each violation into a concrete **Before / After** patch. It ships with a standalone dark/light HTML report and an optional local dashboard on `localhost:3456` with severity filters and one-click **Copy fix** buttons.

> Automated checks cover only part of WCAG. This tool is an engineering aid, not a legal compliance certificate and not legal advice.

---

## Quick start

Requirements: **Node.js 22.12+**, npm, and a Chromium download for Playwright.

```bash
npm install
npx playwright install chromium
npm run build

# Scan one page and generate the report
node dist/index.js scan https://example.com

# Or use the npm script (note the -- before CLI arguments)
npm run scan -- https://example.com --serve always
```

On an interactive terminal the report server starts automatically at **http://127.0.0.1:3456** and the report opens in your browser. In CI, add `--serve always` if you want the server, or use `--serve never` to only write the files.

### Development / test commands

```bash
npm install
npx playwright install chromium   # needed for real scans, not for unit tests
npm test                          # 70 unit + server integration tests, no browser required
npm run typecheck
npm run build
npm run dev -- scan https://example.com
```

---

## What it does

- **Real browser rendering** — Playwright Chromium with a desktop viewport, so client-rendered content is scanned.
- **WCAG 2.1 A/AA rules** — axe-core tags `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa` (the set referenced by EN 301 549 / the EAA).
- **Smart fixes** — rule-specific generators for contrast, images, buttons, links, form labels, page language and more.
- **Same-origin crawler** — Pro mode follows links politely (sequential, configurable delay, asset/logout filtering, unlimited pages).
- **Compliance score** — 0–100 indicator with severity weighting.
- **Standalone report** — one self-contained `eaa-report.html`; no CDN, no external assets, no network requests.
- **Local dashboard** — Express server bound to loopback only, with security headers and a strict CSP.
- **Freemium** — Free mode scans one page and shows every fix. Pro unlocks multi-page crawls, full-site reports and JSON export.
- **Safe output** — all scanned content is escaped; embedded JSON is hardened against `</script>` injection.
- **Library API** — import `eaa-fixer` without running the CLI.

---

## CLI

```text
eaa-fixer scan <url> [options]
eaa-fixer license <key> [options]
```

### `scan` options

| Option | Default | Description |
| --- | --- | --- |
| `-k, --key <key>` | `EAA_LICENSE_KEY` | Polar.sh license key. Invalid keys fall back to Free mode with a warning. |
| `--organization-id <id>` | `POLAR_ORGANIZATION_ID` | Polar organization that issued the key. Defaults to this project's organization. |
| `--benefit-id <id>` | `POLAR_BENEFIT_ID` | Reject keys that belong to a different Polar benefit (product). |
| `-m, --max-pages <n>` | `0` | Maximum pages to crawl in Pro (Pro; 0 = unlimited). Free always scans 1. |
| `-o, --output <dir>` | `eaa-output` | Output directory. |
| `-p, --port <n>` | `3456` / `PORT` | Local report server port. |
| `--serve [mode]` | `auto` | `auto`, `always` or `never`. `auto` serves when stdout is a TTY and `CI` is unset. |
| `--no-open` | open | Do not open the report in a browser. |
| `--headed` | headless | Show the Chromium window. |
| `--timeout <ms>` | `30000` | Per-page navigation / axe timeout (5,000–180,000). |
| `--delay <ms>` | `300` | Delay between crawled pages (0–10,000). |
| `--ignore-https-errors` | off | Accept invalid/self-signed TLS certificates. |
| `--user-agent <ua>` | Chromium default | Custom user agent. |
| `-q, --quiet` | off | No banner or progress. In quiet mode, successful scans print the output path(s). |

### `license` options

```bash
eaa-fixer license XXXX-XXXX --benefit-id 00000000-0000-4000-8000-000000000000
eaa-fixer license XXXX-XXXX --json
```

Exits with code `1` when the key is invalid.

### Environment variables

```bash
EAA_LICENSE_KEY=...
POLAR_ORGANIZATION_ID=bebf5fc0-95c4-44cb-b4d4-b72bd3fa16bd
POLAR_BENEFIT_ID=
EAA_CHECKOUT_URL=https://buy.polar.sh/polar_cl_buPIUhfn4b6efTKzNCDp25FFH1dxplHwSjzib4EPfBj
EAA_LICENSE_ENDPOINT=https://api.polar.sh/v1/customer-portal/license-keys/validate
PORT=3456
```

The CLI calls Node 22's built-in `process.loadEnvFile()`, so a `.env` file in the working directory is loaded automatically. Real environment variables take precedence. See `.env.example`.

---

## Free mode vs Pro

| | Free | Pro |
| --- | --- | --- |
| Pages per run | 1 | **Unlimited** (`--max-pages 0` default) |
| All fixes for the scanned page | ✅ | ✅ |
| Interactive HTML report | ✅ (single page) | ✅ (full site) |
| JSON export | — | ✅ |
| Local dashboard | ✅ | ✅ |
| Pro banner removed | — | ✅ |

Free mode is not crippled: you get the complete fix set for the page you scanned.

👉 **[Get EAA-Fixer Pro ($39 one-time — Unlimited Local Scans)](https://buy.polar.sh/polar_cl_buPIUhfn4b6efTKzNCDp25FFH1dxplHwSjzib4EPfBj)** to unlock unlimited multi-page site crawling and full JSON export.

---

## The auto-fixer

Every fix is returned as a `FixSuggestion` with `before`, `after`, `language`, `confidence`, notes and the WCAG docs link.

| axe-core rule | Generated fix |
| --- | --- |
| `color-contrast` | Uses `src/contrast.ts` to keep the original hue/saturation and walk HSL lightness until the target is met. Normal text targets **4.5:1**, large text **3:1**. The final hex is rounded and re-measured, so the suggested colour cannot fail because of rounding. Outputs an exact CSS rule. |
| `image-alt` | Adds a clear `alt="TODO: …"` placeholder, infers a hint from the filename when useful, and includes instructions for decorative/complex images. |
| `button-name` / `link-name` | Infers an accessible name from SVG `<title>`, `<use href>`, icon classes, `data-*`, ids, hrefs (including social domains) and visible text; adds `aria-label="..."`. |
| `label` / `select-name` | Creates a matching `<label for="...">` and stable `id`, inferred from placeholder, name, autocomplete, type or id. |
| `html-has-lang` | Adds the exact `lang="en"` attribute (with guidance to use the real BCP 47 language). |
| `meta-viewport` | Removes `user-scalable=no` and `maximum-scale=1`, keeping zoom enabled. |
| `frame-title` | Adds a descriptive iframe title (YouTube, Vimeo, Maps, Spotify and filename inference). |
| `document-title` | Supplies a descriptive `<title>` template with manual-review guidance. |
| Anything else | A clearly marked **Manual review** patch with the failure summary and rule link. Nothing is silently dropped. |

Each fix carries a confidence level:

- **Auto-fix** — structural/CSS change is safe to apply.
- **Review wording** — the code is correct but inferred text should be checked by a human.
- **Manual review** — cannot be fixed reliably without context.

### Contrast algorithm

`findAccessibleColor(fg, bg, target)`:

1. Parses hex/rgb/rgba/hsl and common named colours.
2. Composites alpha over the background.
3. Converts the effective foreground to HSL.
4. Searches lightness `0–100` in `0.25%` steps, keeping hue and saturation.
5. Rounds each candidate to a real `#rrggbb` value and measures the rounded colour.
6. Returns the candidate with the smallest lightness change that meets the target, or the closest possible colour with `meets: false` when the background makes it impossible (e.g. mid-grey).

---

## Report

After a scan:

```text
eaa-output/
├── eaa-report.html   # standalone, opens directly or via the local server
└── eaa-report.json   # Pro only
```

The HTML report includes:

- 0–100 compliance score with colour coding and label.
- Summary cards: pages, issues, critical/serious, passed checks.
- Severity filters (Critical, Serious, Moderate, Minor), rule/selector search, page score rings.
- Before/After code panels with one-click **Copy fix** (clipboard API + `execCommand` fallback).
- WCAG level and criterion chips, rule documentation links, failure notes.
- Dark/light/system theme with a persisted toggle.
- Print styles and a skip link.
- Free-mode upsell banner; Pro gets an **Export JSON** button.

The report is fully self-contained: no fonts, analytics, images or scripts are loaded from the network.

### Local dashboard

```bash
eaa-fixer scan https://example.com --serve always
# http://127.0.0.1:3456
```

The Express server:

- binds to `127.0.0.1` only;
- serves exactly `/`, `/report.json` (Pro) and `/health`;
- sets `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy` and a strict CSP;
- disables `x-powered-by` and ETags;
- returns 404 for every other path.

---

## Licensing (Polar.sh)

`src/license.ts` validates keys against Polar's public Customer Portal endpoint:

```http
POST https://api.polar.sh/v1/customer-portal/license-keys/validate
Accept: application/json
Content-Type: application/json

{ "key": "XXXX-XXXX", "organization_id": "bebf5fc0-95c4-44cb-b4d4-b72bd3fa16bd" }
```

This endpoint is explicitly documented as safe for public clients, so no Bearer token or backend proxy is required. It handles valid/invalid keys, HTTP errors, malformed responses, network failures and AbortController timeouts. Validation failures never block a scan — the CLI warns and continues in Free mode.

**About the organization ID:** every Polar license key belongs to an organization. The built-in default (`POLAR_ORGANIZATION_ID` / `--organization-id`) is this project's organization; the key's `organization_id` must match it. Set `POLAR_BENEFIT_ID` (or `--benefit-id`) to additionally pin keys to a single product benefit.

> The endpoint is configurable with `EAA_LICENSE_ENDPOINT`, and the validator expects Polar's `ValidatedLicenseKey` response shape (`status: "granted"`, `expires_at`, `benefit_id`, `customer`, …), so you can point it at a compatible proxy without changing the CLI/report layer.

Where to configure:

1. Create a product with a license-key benefit in Polar.sh.
2. Copy the checkout link into `EAA_CHECKOUT_URL`.
3. Put the organization ID in `POLAR_ORGANIZATION_ID` (optional; defaults to this project's organization).
4. Optionally pin the product benefit with `POLAR_BENEFIT_ID`.
5. Distribute keys. Users run `eaa-fixer scan … --key KEY` or set `EAA_LICENSE_KEY`.

Free-mode report and CLI banners always show your checkout URL.

---

## Programmatic API

```ts
import { scanSite, renderReport, validateLicenseKey } from 'eaa-fixer';

const license = await validateLicenseKey(process.env.EAA_LICENSE_KEY ?? '', {
  organizationId: process.env.POLAR_ORGANIZATION_ID,
  benefitId: process.env.POLAR_BENEFIT_ID,
});

const result = await scanSite({
  url: 'https://example.com',
  maxPages: 5,
  tier: license.valid ? 'pro' : 'free',
  timeoutMs: 30_000,
  delayMs: 300,
});

const html = renderReport({
  ...result,
  generator: { name: 'EAA-Fixer', version: '1.0.0' },
  license: license.valid ? license : null,
  checkoutUrl: 'https://your-store.example/checkout',
  eaaNote: 'Automated testing is not legal advice.',
  wcagTags: ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'],
});
```

The package is ESM-only (`"type": "module"`) and requires Node 22.12+.

---

## Project structure

```text
eaa-fixer/
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── README.md
├── LICENSE
├── .env.example
├── src/
│   ├── index.ts        CLI executable entry (shebang, .env loading, fatal errors)
│   ├── cli.ts          Commander commands, output, server lifecycle
│   ├── api.ts          public programmatic API (package main)
│   ├── scanner.ts      Playwright + axe-core crawler and node enrichment
│   ├── fixer.ts        rule-specific Before/After generators
│   ├── contrast.ts     WCAG maths + accessible-colour search
│   ├── license.ts      Polar.sh validation + freemium helpers
│   ├── report.ts       standalone HTML/CSS/JS report renderer
│   ├── server.ts       Express local report server
│   ├── score.ts        severity counts, 0–100 score, summary aggregation
│   ├── logger.ts       small coloured console helpers
│   ├── types.ts        shared TypeScript types
│   ├── utils.ts        URL, string, hash and formatting helpers
│   └── version.ts      version/constants/WCAG tags
├── tests/
│   ├── contrast.test.ts
│   ├── fixer.test.ts
│   ├── license.test.ts
│   ├── report.test.ts
│   ├── score.test.ts
│   ├── server.test.ts
│   └── utils.test.ts
└── eaa-output/         generated reports (gitignored)
```

---

## Scoring

The score is an indicator, not a certification.

```text
score = 100 × (1 − weightedFailures / (weightedFailures + passedChecks))
```

Weights per failing element: **critical 2.0**, **serious 1.5**, **moderate 1.0**, **minor 0.5**. Passed checks come from axe's `passes`. This prevents a large number of passing rules from completely hiding serious failures while still reflecting page coverage. If every page fails to load, the score is 0.

---

## Security & privacy

- Scans run locally in Chromium.
- The only outbound request made by the tool itself (other than the site being scanned) is license validation to the configured endpoint.
- The report contains no telemetry, remote fonts, CDNs or external assets.
- The server is loopback-only; do not expose it to a network.
- Scanned HTML is escaped before rendering, and inline JSON escapes `<`, `>`, `&`, U+2028/U+2029.
- Forms are never submitted; the crawler follows GET links only.

The crawler does **not** parse `robots.txt`. Only scan sites you own or are authorized to test, and keep `--max-pages` / `--delay` considerate.

---

## Limitations

- Automated tooling cannot detect every WCAG issue. Keyboard traps, meaningful reading order, cognitive load, captions, alt-text quality, error-message clarity and real screen-reader behaviour still need manual testing.
- axe-core can return `incomplete` results for complex backgrounds, canvas, cross-origin iframes and custom widgets. The report counts them but does not generate fixes.
- The fixer is deliberately conservative for unknown rules: it produces a manual-review patch instead of guessing.
- Large sites: crawling is sequential by design. Increase `--max-pages` and lower `--delay` only on sites you control.
- The EAA applies from **28 June 2025** and references EN 301 549 / WCAG 2.1 AA. Legal obligations vary by product/service and member state — consult a qualified professional.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Chromium is not installed for Playwright` | `npx playwright install chromium` |
| Missing Linux system libraries | `npx playwright install-deps chromium` (may require sudo) |
| `Port 3456 is already in use` | `--port 3457` |
| No server starts in CI | Use `--serve always`; automatic serving is TTY-only |
| Invalid license key | Check `eaa-fixer license KEY`; scans continue in Free mode |
| Report looks unstyled | Open the generated file directly, or serve it; it should not need network access |
| Pages with `HTTP 404` appear | They were linked from the site; the report shows the status code. Remove dead links or reduce `--max-pages`. |

---

## License

MIT. See [LICENSE](LICENSE).
