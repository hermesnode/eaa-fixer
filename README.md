# EAA-Fixer

**Scan a website for European Accessibility Act (EAA) / WCAG 2.1 AA issues and get copy-pasteable code fixes — not just a list of complaints.**

EAA-Fixer drives headless Chromium with Playwright, runs axe-core, then turns every violation into a concrete **Before / After** patch. You get a standalone HTML report and a local dashboard with severity filters and one-click **Copy fix** buttons.

> Automated checks cover only part of WCAG. This tool is an engineering aid, not a legal compliance certificate and not legal advice.

---

## What it does

- **Real browser rendering** — Chromium via Playwright, so client-rendered content is scanned.
- **WCAG 2.1 A/AA rules** — the axe-core tag set referenced by EN 301 549.
- **Smart fixes** — contrast, images, buttons, links, form labels, page language, iframe titles and more.
- **Same-origin crawler** — Pro follows links politely (sequential, configurable delay, asset/logout filtering).
- **Compliance score** — 0–100 indicator with severity weighting.
- **Standalone report** — one self-contained HTML file, no CDN, no telemetry.
- **Exact colour search** — keeps hue/saturation and walks lightness until the WCAG target is met.

### Fixes generated

| axe-core rule | Generated fix |
| --- | --- |
| `color-contrast` | Exact CSS rule with an accessible colour (4.5:1 normal, 3:1 large) |
| `image-alt` | `alt` placeholder inferred from the filename, plus instructions |
| `button-name` / `link-name` | Inferred accessible name in `aria-label` |
| `label` / `select-name` | Matching `<label for="…">` with a stable `id` |
| `html-has-lang` | Correct `lang` attribute |
| `meta-viewport` | Restores pinch-zoom |
| `frame-title` | Descriptive iframe title |
| Anything else | Clearly marked **Manual review** patch |

---

## Free vs Pro

| | Free | Pro |
| --- | --- | --- |
| Pages per run | 1 | Up to 100,000 |
| All fixes for the scanned page | ✅ | ✅ |
| Standalone HTML report | ✅ | ✅ |
| Full-site report | — | ✅ |
| JSON export | — | ✅ |

👉 **[Get EAA-Fixer Pro ($39 one-time)](https://buy.polar.sh/polar_cl_buPIUhfn4b6efTKzNCDp25FFH1dxplHwSjzib4EPfBj)**

---

## Requirements

- **Node.js 22.12+**
- Chromium for Playwright (`npx playwright install chromium`)

## After purchase

Checkout is handled by Polar. Your order confirmation and the Polar customer portal give you:

1. a **license key** — activate with `--key` or `EAA_LICENSE_KEY`; and
2. the **download archive** containing the full source and a prebuilt `dist/`.

```bash
unzip eaa-fixer-1.0.2.zip
cd eaa-fixer-1.0.2
npm ci
npx playwright install chromium
node dist/index.js scan https://example.com --key YOUR-KEY
```

The report is written to `eaa-output/eaa-report.html` and served on `http://127.0.0.1:3456` when you use `--serve always`.

## Test-drive before buying

Run the Free tier on a single page to see the full fix set for that page. Every fix is included in Free mode; Pro removes the page limit and adds JSON export.

---

## Limitations

- Automated tooling cannot detect every WCAG issue. Keyboard traps, reading order, cognitive load, captions and real screen-reader behaviour still need manual testing.
- axe-core can return `incomplete` results for complex backgrounds, canvas, cross-origin iframes and custom widgets.
- The EAA applies from **28 June 2025** and references EN 301 549 / WCAG 2.1 AA. Obligations vary by service and member state — consult a qualified professional.

## License

Commercial, proprietary. See `LICENSE` in the download. Not for redistribution.
