# Josh

QA automation engineer. I build test frameworks — and prove they actually run.

Most testing portfolios are a list of tools. These two are things you can click
on and verify: live CI, a published report, a deployed app, and honest notes on
what is proven versus what is still scaffolding.

---

## 🧪 [mobileionic-qa-framework](https://github.com/joshsake/mobileionic-qa-framework)

A QA framework for a hybrid mobile stack — Ionic/Capacitor app, C#/.NET API,
Playwright, Appium, k6, GitHub Actions.

**[▶ Live test report](https://joshsake.github.io/mobileionic-qa-framework/qa-report/)** — Allure output, published automatically from the latest run on `main`.

| Layer | Verified in CI |
|---|---|
| API + contract tests (ajv schema validation) | 40 passing, 1 skipped |
| Web E2E (Chromium, Firefox, WebKit, Mobile Chrome, Mobile Safari) | 36 passing, 1 skipped |
| Mobile E2E (Appium/WebdriverIO) | Login green on **Android API 33 + 34** — 7 passing, 5 skipped |
| Performance (k6 load / stress / spike) | Green |

**What it demonstrates:**

- **Hybrid mobile automation done correctly.** The mobile suite originally located
  elements by accessibility id — which can never resolve `data-testid`, a DOM
  attribute living inside the Capacitor WebView. Rewritten to switch into the
  `WEBVIEW_*` context, survive app relaunches (terminating the app tears down the
  renderer the driver is attached to), and reach into `ion-input`'s shadow DOM.
- **Telling real bugs apart from environment artifacts.** Soft-keyboard checks
  passed on API 34 but failed every retry on API 33 — evidence it was the headless
  emulator, not the code. Those two are skipped with the reasoning written down;
  the rest run with retries.
- **Mocks that mirror the real service.** The mock API reproduces the .NET
  controller's merge-on-PUT semantics and even its unscoped list endpoint, because
  a mock stricter than the real thing hides defects instead of catching them.
- **Defects documented, not papered over.** Two known issues ship as skipped specs
  encoding the expected behaviour, so they start enforcing the moment they're fixed.

---

## 🧭 [wayfarer](https://github.com/joshsake/wayfarer)

A travel-matching app — answer five questions about how you like to travel, get
three destinations scored against your answers, with the reasons why.

**[▶ Try it live](https://wayfarer-xi.vercel.app)**

Next.js 16 (App Router) · Tailwind v4 · Supabase · Playwright · GitHub Actions

**What it demonstrates:** the other half of quality — building a product with
testability designed in rather than bolted on.

- **Architecture that is testable on purpose.** Scoring is a pure `rank()`
  function, separated from the `recommend()` fetch — so the logic can be tested
  without a network or a database in the way.
- **Fails loudly, deliberately.** The app throws at startup when its Supabase
  configuration is missing, so a misconfiguration surfaces immediately instead of
  quietly rendering an empty results page.
- **Security judgment in the open.** `.env.example` documents why the publishable
  key is safe to expose (Row Level Security grants read-only access) and warns
  never to put a service-role key behind a `NEXT_PUBLIC_` prefix.
- **CI from the start** — build plus Playwright suite on every push.

---

## Toolbox

**Testing** Playwright · Appium · WebdriverIO · k6 · Allure · ajv contract validation
**Mobile** Ionic · Capacitor · Android (UiAutomator2) · emulator + device matrices
**Stack** TypeScript · C#/.NET · Next.js · Supabase · SQL
**Infra** GitHub Actions · Docker · matrix CI · published reporting

---

## How I work

Testing is only worth what it can prove. I'd rather ship a suite with five
verified tests and a written list of what isn't covered than fifty tests nobody
has watched run. Every status claim in these repos is backed by a CI run, and
where something isn't proven yet, it says so.

<!-- OPTIONAL — uncomment and fill in if you want inbound contact:
📫 Available for contract QA / SDET work — <your preferred contact>
-->
