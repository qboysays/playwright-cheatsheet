# Playwright Automation Cheatsheet (Beginner → Advanced → Industry)

Your fast, practical reference to go from zero → production-grade Playwright tests. All examples default to **TypeScript** with the built‑in **@playwright/test** runner.

---

## 1) Setup & Basics

### Installation & Project Setup
```bash
# 1) Init Node project
npm init -y

# 2) Install Playwright (TS recommended)
npm i -D @playwright/test typescript ts-node tsconfig-paths

# 3) Install browsers & helpers
npx playwright install
# (Optionally) with system deps
npx playwright install --with-deps

# 4) Initialize TS config (if you don’t have one)
npx tsc --init --target ES2022 --module commonjs
```

**Best practice**: Pin Playwright to a version in `devDependencies` for reproducible CI builds.

### Project Structure & Configuration
```
📦 your-app/
├─ 📁 tests/                  # Test files (co-located by feature is OK)
│  ├─ auth.spec.ts
│  └─ checkout.spec.ts
├─ 📁 fixtures/               # Custom fixtures & test utils
│  └─ auth.fixtures.ts
├─ 📁 pages/                  # Page Objects (POM)
│  ├─ LoginPage.ts
│  └─ CartPage.ts
├─ 📁 helpers/                # Generic helpers (e.g., api, data, date)
├─ playwright.config.ts      # Global config
└─ package.json
```

**`playwright.config.ts` (minimal):**
```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  timeout: 30_000,
  expect: { timeout: 5_000 },
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  reporter: [['html', { open: 'never' }], ['list']],
  use: {
    baseURL: 'https://your-app.example',
    headless: true,
    trace: 'on-first-retry',
    video: 'retain-on-failure',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'Chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'Firefox',  use: { ...devices['Desktop Firefox'] } },
    { name: 'WebKit',   use: { ...devices['Desktop Safari'] } },
  ],
});
```

**Best practice**: Keep `use.baseURL` set and prefer `page.goto('/')` over absolute URLs.

### Writing & Running the First Test
```ts
// tests/example.spec.ts
import { test, expect } from '@playwright/test';

test('homepage has title and links to docs', async ({ page }) => {
  await page.goto('/');
  await expect(page).toHaveTitle(/Your App/);
  await page.getByRole('link', { name: 'Docs' }).click();
  await expect(page).toHaveURL(/.*docs/);
});
```
Run:
```bash
npx playwright test
npx playwright test tests/example.spec.ts --debug      # Inspector
npx playwright show-report                            # Open HTML report
```

### Playwright CLI Usage (greatest hits)
```bash
npx playwright test                 # run all
npx playwright test login.spec.ts   # single file
npx playwright test -g "login"      # by title
npx playwright test --headed        # headed mode
npx playwright test --project=WebKit
npx playwright codegen https://example.com
npx playwright show-trace trace.zip
```

**Pro tip**: `--ui` launches the Playwright Test UI for filtering & debugging.

---

## 2) Core Concepts

### Selectors (Prefer Locators)
```ts
// Role-based (accessible, resilient)
page.getByRole('button', { name: 'Submit' });

// Test IDs (set data-testid="...")
page.getByTestId('cart-count');

// Text & CSS
page.getByText('Welcome');
page.locator('form#login input[name="email"]');

// Chaining & filtering
page.locator('.row').nth(2).getByRole('link', { name: /details/i });
page.locator('li', { hasText: 'Pro Plan' });
```
**Best practice**: Prefer **`getByRole`** and **`getByTestId`**. Avoid brittle CSS like `nth-child`.

### Navigation & User Actions
```ts
await page.goto('/account');
await page.getByLabel('Email').fill('me@example.com');
await page.getByLabel('Password').pressSequentially('S3cret!');
await page.getByRole('button', { name: 'Sign in' }).click();

// Keyboard & mouse
await page.keyboard.press('Control+K');
await page.mouse.move(100, 200);
await page.mouse.down();
await page.mouse.up();
```
**Pro tip**: Use `pressSequentially` for human-like typing when apps debounce rapid input.

### Assertions (Soft vs Hard)
```ts
import { test, expect } from '@playwright/test';

test('assertions', async ({ page }) => {
  await page.goto('/');

  // Hard assertions (fail test immediately)
  await expect(page).toHaveTitle(/Dashboard/);

  // Soft assertions (collect, then fail at end)
  test.soft(expect(page.getByTestId('badge'))
    .toHaveText('PRO'));
});
```
**Best practice**: Use **soft** asserts for non-critical UI details to avoid masking primary failures.

### Waits (Auto‑wait FTW)
```ts
// Auto-wait: built into locator actions & expect
await page.getByRole('button', { name: 'Save' }).click();
await expect(page.getByText('Saved')).toBeVisible();

// Explicit waits (sparingly)
await page.waitForURL(/checkout/);
await page.waitForLoadState('networkidle');

// Avoid fixed sleeps
// BAD: await page.waitForTimeout(3000)
```
**Best practice**: Let **locators & `expect`** wait for you. Use explicit waits only for navigation or network idleness.

### Screenshots & Video
```ts
// Per test
await page.screenshot({ path: 'screens/home.png', fullPage: true });

// Config (recommended)
use: {
  screenshot: 'only-on-failure',
  video: 'retain-on-failure',
  trace: 'on-first-retry'
}
```
**Pro tip**: Pair **trace + video + screenshot on failure** for near-100% repro without reruns.

---

## 3) Intermediate Topics

### Organizing Tests: Suites, Fixtures, Hooks
```ts
// fixtures/auth.fixtures.ts
import { test as base } from '@playwright/test';

export const test = base.extend<{
  authUser: { email: string; token: string };
}>({
  authUser: async ({ request }, use) => {
    const res = await request.post('/api/login', { data: { email: 'e@x.com', password: 'pw' }});
    const token = (await res.json()).token;
    await use({ email: 'e@x.com', token });
  },
});
export const expect = test.expect;
```
```ts
// tests/account.spec.ts
import { test, expect } from '../fixtures/auth.fixtures';

test.describe('Account', () => {
  test.beforeEach(async ({ page, authUser }) => {
    await page.addInitScript(token => localStorage.setItem('token', token), authUser.token);
  });

  test('profile loads', async ({ page }) => {
    await page.goto('/profile');
    await expect(page.getByText('Your Profile')).toBeVisible();
  });
});
```
**Best practice**: Use **fixtures** for auth, data seeding, and environment setup—keeps tests clean & fast.

### Configuration & Environment Variables
```ts
// playwright.config.ts
use: {
  baseURL: process.env.BASE_URL ?? 'http://localhost:3000',
}
```
```bash
# .env (use dotenv in config if needed)
BASE_URL=https://staging.example.com
```
**Pro tip**: Map **projects to environments** (e.g., `Staging Chrome`, `Prod Smoke`).

### Data‑Driven Testing (Parametrization)
```ts
const users = [
  { name: 'Standard', email: 'std@example.com' },
  { name: 'Admin', email: 'admin@example.com' },
];

for (const u of users) {
  test(`${u.name} can login`, async ({ page }) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill(u.email);
    await page.getByLabel('Password').fill('secret');
    await page.getByRole('button', { name: 'Sign in' }).click();
    await expect(page.getByText('Welcome')).toBeVisible();
  });
}
```
**Best practice**: Keep datasets small for UI; push heavy combos to API tests.

### Parallel Execution
```ts
// playwright.config.ts
export default defineConfig({
  fullyParallel: true,
  workers: process.env.CI ? 4 : undefined,
  shard: process.env.CI ? { total: 2, current: parseInt(process.env.SHARD || '1') } : undefined,
});
```
**Pro tip**: Prefer **test isolation** over serial suites. Use `test.describe.configure({ mode: 'serial' })` only for true dependencies.

### Reusable Components & Utilities (POM + Helpers)
```ts
// pages/LoginPage.ts
import { Page, Locator } from '@playwright/test';
export class LoginPage {
  readonly email: Locator; readonly password: Locator; readonly submit: Locator;
  constructor(private page: Page) {
    this.email = page.getByLabel('Email');
    this.password = page.getByLabel('Password');
    this.submit = page.getByRole('button', { name: 'Sign in' });
  }
  async login(email: string, password: string) {
    await this.email.fill(email);
    await this.password.fill(password);
    await this.submit.click();
  }
}
```
**Best practice**: Keep POMs **thin** (only actions/selectors). Assertions live in tests.

---

## 4) Advanced & Industry‑Level Practices

### Cross‑Browser Projects
```ts
projects: [
  { name: 'Chromium', use: { ...devices['Desktop Chrome'] } },
  { name: 'Firefox',  use: { ...devices['Desktop Firefox'] } },
  { name: 'WebKit',   use: { ...devices['Desktop Safari'] } },
]
```
**Pro tip**: Run **smoke** cross‑browser on PR; full matrix nightly.

### Mobile & Device Emulation
```ts
projects: [
  { name: 'iPhone 14', use: { ...devices['iPhone 14 Pro'] } },
  { name: 'Pixel 7', use: { ...devices['Pixel 7'] } },
]
```
**Best practice**: Validate **touch/viewport** behaviors; avoid desktop-only selectors.

### API Testing with Playwright
```ts
import { test, expect, request } from '@playwright/test';

test('API: create order', async ({ request }) => {
  const res = await request.post('/api/orders', { data: { sku: 'SKU1', qty: 2 } });
  expect(res.ok()).toBeTruthy();
  const body = await res.json();
  expect(body.id).toBeDefined();
});
```
**Pro tip**: Use **API tests** for permutations; UI tests for critical happy paths.

### Authentication Strategies
```ts
// 1) Storage state (fast re-use)
// global-setup.ts
import { chromium, FullConfig } from '@playwright/test';
export default async function globalSetup(config: FullConfig) {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto(config.projects[0].use!.baseURL as string);
  await page.getByLabel('Email').fill('e@x.com');
  await page.getByLabel('Password').fill('pw');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await page.context().storageState({ path: 'storageState.json' });
  await browser.close();
}
```
```ts
// playwright.config.ts
import type { FullConfig } from '@playwright/test';
export default defineConfig({
  globalSetup: require.resolve('./global-setup'),
  use: { storageState: 'storageState.json' },
});
```
**OAuth tips**: seed cookies via API, or use **device code flow** in headless CI.

### Handling Flakiness & Retries
```ts
// Config
retries: process.env.CI ? 2 : 0,
use: { trace: 'on-first-retry' }

// In-test resilient patterns
await expect(page.getByRole('alert')).toHaveText(/saved/i);
await expect.poll(async () => (await page.locator('.count').innerText())).toBe('3');
```
**Best practice**: Eliminate sleeps; prefer **web-first assertions, polling, and deterministic data**.

### CI/CD Integration (examples)
**GitHub Actions** `.github/workflows/tests.yml`
```yaml
name: e2e
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test --reporter=html
      - uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report
```
**Jenkins (declarative)**
```groovy
pipeline {
  agent any
  stages {
    stage('Test') {
      steps {
        sh 'npm ci'
        sh 'npx playwright install --with-deps'
        sh 'npx playwright test --reporter=html'
        archiveArtifacts artifacts: 'playwright-report/**', fingerprint: true
      }
    }
  }
}
```
**Azure Pipelines**
```yaml
pool: { vmImage: 'ubuntu-latest' }
steps:
  - task: NodeTool@0
    inputs: { versionSpec: '20.x' }
  - script: |
      npm ci
      npx playwright install --with-deps
      npx playwright test --reporter=html
    displayName: Run Playwright
```
**Pro tip**: Always **upload report + traces** as build artifacts.

### Scaling Large Test Suites
- Use **tags** in titles: `[smoke]`, `[regression]`, then filter with `-g "[smoke]"`.
- Split suites by **projects** (browsers/devices) and **folders** (feature areas).
- **Shard** by CI node; cache `node_modules` & browsers.
- Use a **testIdAttribute** (`data-testid`) app-wide for stable selectors.

---

## 5) Debugging & Reporting

### Playwright Inspector & Trace Viewer
```bash
# Inspector
PWDEBUG=1 npx playwright test
npx playwright test --debug

# Trace viewer
npx playwright show-trace trace.zip
```
**Best practice**: Enable `trace: 'on-first-retry'` to auto-collect on flakes.

### Debugging Failed Tests
- Re-run last failure: `npx playwright test --last-failed --debug`
- Use `test.info().attach(...)` to add logs/screenshots.
- Add `test.slow()` for heavy cases to increase timeout.

```ts
// Attach custom logs
import { test } from '@playwright/test';
test('attach example', async ({ page }, testInfo) => {
  await testInfo.attach('env', { body: JSON.stringify(process.env, null, 2), contentType: 'application/json' });
});
```

### Custom Reporters & Dashboards
```ts
// reporters/myReporter.ts
import type { Reporter, TestCase, TestResult } from '@playwright/test/reporter';
export default class MyReporter implements Reporter {
  onTestEnd(test: TestCase, result: TestResult) {
    console.log(`[${result.status.toUpperCase()}] ${test.title} (${result.duration}ms)`);
  }
}
```
```ts
// playwright.config.ts
reporter: [['./reporters/myReporter.ts'], ['html']]
```
**Pro tip**: For dashboards, emit JSON & push to Elastic/Datadog; link artifacts per CI job.

---

## 6) Tips, Tricks & Hacks

### Efficient Selectors & Locator Strategies
- Prefer **`getByRole`**, **`getByLabel`**, **`getByTestId`** → accessible & stable.
- Use **`locator({ has, hasText })`** to scope within regions.
- Avoid brittle selectors: `nth-child`, deep CSS chains.

### Speeding Up Execution
- Run **headed only locally**; headless in CI.
- Disable heavy artifacts by default (`video/screenshot` only on failure).
- Use **API + DB seeding** to put app in state before UI steps.
- Parallelize with **workers**; keep tests independent.

### Handling Test Dependencies Smartly
- Use **fixtures** for login, seeds, and cleanup.
- Prefer **idempotent APIs** for setup/teardown.
- For queues/webhooks, **mock network**: `page.route('**/payments', route => route.fulfill(...))`.

### Avoiding Anti‑Patterns
- ❌ `waitForTimeout` (sleep). Use auto‑wait or `expect`.
- ❌ Asserting after navigation without a wait.
- ❌ Over-coupled POMs with assertions.

### Hidden Gems of Playwright
- **Codegen**: `npx playwright codegen <url>` to scaffold tests.
- **Retries**: config or per-test `test.retry(2)` for known flakes.
- **Tracing**: `trace: 'on' | 'retain-on-failure' | 'on-first-retry'`.
- **`test.step`**: group steps for clearer traces.
- **Network Control**: `route`, `request` fixture for API setup.

```ts
// test.step & network mock
await test.step('mock pricing API', async () => {
  await page.route('**/pricing', route => route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify({ price: 99 })
  }));
});
```

---

## 7) Ready‑to‑Copy Snippets (Quick Grab)

**Retry a flaky test only on CI**
```ts
if (process.env.CI) test.describe.configure({ retries: 2 });
```

**Test with different locales**
```ts
test.use({ locale: 'fr-FR' });
```

**File upload**
```ts
await page.setInputFiles('input[type=file]', 'tests/fixtures/sample.pdf');
```

**Download handling**
```ts
const [ download ] = await Promise.all([
  page.waitForEvent('download'),
  page.getByRole('button', { name: 'Export' }).click(),
]);
await download.saveAs('downloads/report.csv');
```

**Console error guard**
```ts
const errors: string[] = [];
page.on('console', msg => msg.type() === 'error' && errors.push(msg.text()));
// ... run steps
expect(errors).toEqual([]);
```

**Test IDs globally**
```ts
// playwright.config.ts
use: { testIdAttribute: 'data-testid' }
```

---

## 8) Quick Checklist ✅
- [ ] Stable selectors (role/label/testid)
- [ ] No sleeps; use auto-waits & `expect`
- [ ] Storage state for auth
- [ ] Artifacts on failure (trace/video/screenshot)
- [ ] Parallel, isolated tests
- [ ] CI uploads reports & traces
- [ ] POM kept thin; fixtures for setup
- [ ] Cross-browser smoke nightly

---

**Keep this handy**—it’s designed for day-to-day, production-grade Playwright work. Add your own project-specific snippets over time! 🚀

