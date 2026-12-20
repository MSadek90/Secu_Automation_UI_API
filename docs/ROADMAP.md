# Roadmap

| Phase | Goal | Deliverable | Status |
|---|---|---|---|
| 0. Setup | Tooling decisions, repository | ADR-0001..0003, this repo | ✅ Done |
| 1. Design | Framework design from official docs | Framework design + ADRs (build tool, runner, reporting, locators) | ✅ Done |
| 2. Walking skeleton | One test running end-to-end in CI | Green CI pipeline | ✅ Done |
| 3. Expansion | Smoke → API → Regression | Smoke suite running on every deployment | ⏳ |
| 4. Performance | k6 scenarios | Capacity report | ⏳ |
| 5. Full CI/CD | Smoke per deploy, regression nightly, performance pre-release | Release gate | ⏳ |
| 6. Mobile | Guard app automation with Appium | Mobile smoke suite | ⏳ |

## Phase 1 — Reading Plan

Pages are studied when they are about to be applied: framework-design fundamentals before implementation, the rest during the build.

**Before implementation** — [Selenium docs](https://www.selenium.dev/documentation/)

- [x] Test Practices: Overview
- [x] Test Practices: Testing Types
- [x] Encouraged: Page Object Models
- [x] Test Practices: Design Strategies (builds on Page Objects)
- [x] Encouraged: Locators
- [x] WebDriver: Waits
- [x] Encouraged: Generating Application State
- [x] Encouraged: Avoid Sharing State · Test Independency · Fresh Browser per Test
- [x] Discouraged (all applicable pages)
- [x] AI Agents → project rules file (`CLAUDE.md`, first version; update after Waits)

**During the build**

- [x] Encouraged: Improved Reporting
- [x] Encouraged: Mock External Services
- [x] Encouraged: Domain Specific Language
- [x] Encouraged: Fluent API

**k6** ([Docs](https://grafana.com/docs/k6/latest/)) — Phase 4

- [ ] Get Started
- [ ] Test Types
- [ ] Thresholds
- [ ] Automated Performance Testing

## Pending Decisions

- [x] BDD layer (Cucumber): not adopted (ADR-0005)
- [x] Browser matrix: `DriverFactory`, Chrome first (R-38)
- [x] Test data setup: REST Assured form requests (R-39)
- [ ] Parallel test execution: in the plan, designed after the first tests run
- [x] Cleanup mechanism: HTTP delete (ADR-0007); verify soft vs. hard delete before the project-creation test

## Open Items

- [ ] Compare Demo vs Live `.env` (Pusher app, Firebase project) before any load test
- [ ] Automatic code review with Claude in GitHub Actions + auto-merge when `tests` and the review gate pass; sensitive paths (`.github/`, `pom.xml`, rules) keep a code-owner review (ADR-0012)
- [ ] Remove the `QA Project` test projects kept on the demo, then turn cleanup back on (`test-cases/project.md`)
- [ ] Ask the vendor to disable real SMS and email on the demo, so test clients can be created per test
