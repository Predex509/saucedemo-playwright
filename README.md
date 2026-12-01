# SauceDemo Playwright Tests

A beginner Playwright + TypeScript project that tests the login page of [saucedemo.com](https://www.saucedemo.com).

## What is tested

`tests/login.spec.ts` has two tests, and each one runs on Chromium, Firefox and WebKit (6 runs in total):

| Test | Credentials | Expected result |
|------|-------------|-----------------|
| Valid login | `standard_user` / `secret_sauce` | The "Products" title is visible |
| Invalid login | `wrong_user` / `wrong_pass` | The error "Username and password do not match" is visible |

## Install

You need [Node.js](https://nodejs.org) 18 or newer.

```bash
npm install
npx playwright install --with-deps
```

## Run the tests

```bash
npx playwright test                    # all browsers, headless
npx playwright test --project=chromium # one browser only
npx playwright test --headed           # watch the browser
npx playwright test --ui               # interactive UI mode
```

## Open the report

After a run, open the HTML report:

```bash
npx playwright show-report
```

## CI

`.github/workflows/playwright.yml` runs the tests on GitHub Actions on every push and pull request to `main`/`master`, and uploads the report as an artifact.
