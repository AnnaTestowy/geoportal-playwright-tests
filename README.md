# Geoportal Playwright Tests

[![Playwright Tests](https://github.com/AnnaTestowy/geoportal-playwright-tests/actions/workflows/playwright.yml/badge.svg)](https://github.com/AnnaTestowy/geoportal-playwright-tests/actions/workflows/playwright.yml)

End-to-end test suite for [geoportal.gov.pl](https://www.geoportal.gov.pl/), Poland's national geospatial data portal, built with **Playwright** and **TypeScript**.

This is a learning project: I'm building it test by test while learning test automation, so the Page Object Model, fixtures, and CI setup are deliberately kept simple and grow as new concepts are added (see [Roadmap](#roadmap) below).

## About me

QA Engineer with 5+ years in software testing and 12 years of earlier experience as a GIS specialist (national spatial databases: BDOT10k, GESUT, EMUiA). I'm using this repo to learn Playwright and TypeScript from scratch and to combine both backgrounds — testing and geodata — in one project.

[LinkedIn](https://www.linkedin.com/in/annamajewska/)

## Tech stack

- [Playwright](https://playwright.dev/) with TypeScript
- Page Object Model
- GitHub Actions for CI
- Cross-browser: Chromium, Firefox, WebKit

## What's covered

| Test | What it checks |
|---|---|
| `strona główna ma poprawny tytuł` | The home page title contains "Geoportal" |
| `link Dane jest widoczny na stronie głównej` | The "Dane" navigation link is visible on the home page |
| `link BDOT10k prowadzi do strony bazy` | Hovering "Dane" and clicking the BDOT10k link navigates to the correct page (heading visible) |

## Project structure

```
pages/              # Page Object Model classes
  HomePage.ts
tests/              # Test specs
  geoportal.spec.ts
.github/
  workflows/        # CI pipeline (GitHub Actions)
  pull_request_template.md
.claude/
  skills/create-pr/ # Custom Claude Code skill: generates a structured PR description
playwright.config.ts
```

## CI/CD

Every push and pull request to `main` triggers a GitHub Actions workflow that:
1. installs dependencies and browsers,
2. runs the full suite on **Chromium, Firefox and WebKit**,
3. uploads the HTML test report as a build artifact (kept for 30 days), even if a test fails.

## Running locally

```bash
npm ci
npx playwright install
npx playwright test          # run all tests, all browsers
npx playwright show-report   # open the last HTML report
```

## Workflow

Changes go through a branch → commit → push → pull request → CI → merge cycle. Pull requests follow a [structured template](.github/pull_request_template.md), and a custom Claude Code skill (`/create-pr`) helps draft the PR description from the diff.

## Roadmap

- [ ] Move repeated navigation (hover "Dane" → click BDOT10k) into a `HomePage` method
- [ ] More Page Objects for other Geoportal sections
- [ ] Fixtures for shared setup
- [ ] API tests (`request` context)
- [ ] `baseURL` in config, `.env` for environment-specific settings
- [ ] Trace Viewer artifacts in CI
