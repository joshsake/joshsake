# Josh

Software engineer — test architecture and applied AI. I build test frameworks,
and lately the multi-agent systems that run them, and prove both actually work.

Most portfolios are a list of tools. These are things you can click on and
verify: live CI, a published report, a deployed app, a board you can query, and
honest notes on what is proven versus what is still scaffolding.

---

## 🧠 [blackboard-hub](https://github.com/joshsake/blackboard-hub)

A test framework where every layer is its own AI agent session — Playwright +
Jest for API, Playwright for UI, k6 for load, a docs lane — coordinated through
a shared blackboard instead of through a human copy-pasting state between
windows. A direct mapping of the 1970s blackboard architecture (Hearsay-II)
onto Claude Code sessions.

Claude Code · Agent Skills · git worktrees · Playwright · Jest · k6 · GitHub template

**What it demonstrates:**

- **Classic architecture, not prompt-and-pray.** Board = append-only logs folded
  into current state; knowledge sources = lanes; control shell = the hub session.
- **One owner per entry, enforced by the CLI.** A lane cannot supersede another
  lane's entry; disagreement surfaces as a `question` for the hub to arbitrate
  instead of one agent silently overwriting another.
- **Verified to fail.** No spec counts as coverage until it has been shown red
  against a deliberately broken target — the guard against agent-written suites
  that pass while asserting nothing.
- **Portable by design.** The hub owns no product code; registered targets point
  the same lanes at any project. 55 board checks, 27 Playwright specs and 19
  Jest tests run against the default target in CI.
- **Honest about where it departs from the model.** Activation is push, not
  opportunistic; CI results have no author yet. Written down, not hidden.

---

## 🧪 [mobileionic-qa-framework](https://github.com/joshsake/mobileionic-qa-framework)

A QA framework for a hybrid mobile stack — Ionic/Capacitor app, C#/.NET 8 API,
Playwright, Appium, k6, GitHub Actions.

**[▶ Live test report](https://joshsake.github.io/mobileionic-qa-framework/qa-report/)** — Allure output, published automatically from the latest run on `main`.

| Layer | Verified in CI |
|---|---|
| Unit (Angular) | 94 passing, ~98% line / 100% branch coverage, gate enforced |
| Web E2E (Chromium, Firefox, WebKit, Mobile Chrome, Mobile Safari) | 36 passing |
| API + contract tests (ajv schema validation) | 40 passing |
| Accessibility (axe-core, WCAG 2.1 A/AA) | Gated against a documented baseline |
| Mobile E2E (Appium/WebdriverIO, real Android emulators) | 23 passing — login and workouts against a live API |
| Performance (k6 load / stress / spike) | Thresholds enforced |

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
- **Defects documented, not papered over.** Seven real defects found by the suite
  are written up, and the specs that cover them ship as skipped so they start
  enforcing the moment the defects are fixed. The most interesting one sat in the
  gap *between* layers that were each individually green.

---

## 🧭 [wayfarer](https://github.com/joshsake/wayfarer)

A travel-matching app — answer five questions about how you like to travel, get
three destinations scored against your answers, with the reasons why. It also
splits a multi-country trip into an ordered itinerary, again with the reasons.

**[▶ Try it live](https://wayfarer-xi.vercel.app)**

Next.js 16 (App Router) · Tailwind v4 · Supabase · Playwright · Vitest · Vercel · GitHub Actions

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
- **CI from the start** — build plus Playwright suite on every push. It is also
  blackboard-hub's first registered target, tested from the outside as a real
  QA org would.

Also: [k6-performance-lab](https://github.com/joshsake/k6-performance-lab) —
smoke / load / stress / spike / soak / breakpoint profiles against a sample API
with a deliberate bottleneck, per-endpoint SLOs, measured on a clean runner every push.

---

## Toolbox

**AI / agentic** Claude Code · MCP · agent skills · multi-agent orchestration · blackboard coordination · mutation-verified specs
**Testing** Playwright · Appium · WebdriverIO · k6 · Jest · Vitest · Allure · axe-core · ajv contract validation
**Mobile** Ionic · Capacitor · Android (UiAutomator2) · emulator + device matrices
**Stack** TypeScript · Node.js · C#/.NET · Next.js · Angular · Supabase · SQL
**Infra** GitHub Actions · GitHub Pages · Vercel · Docker · matrix CI · published reporting

---

## How I work

Testing is only worth what it can prove. I'd rather ship a suite with five
verified tests and a written list of what isn't covered than fifty tests nobody
has watched run. Every status claim in these repos is backed by a CI run, and
where something isn't proven yet, it says so.

<!-- OPTIONAL — uncomment and fill in if you want inbound contact:
📫 Open to Software Engineer / SDET roles — <your preferred contact>
-->
