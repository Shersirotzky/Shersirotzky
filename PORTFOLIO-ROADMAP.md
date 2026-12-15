# QA Portfolio Roadmap

Audit snapshot: 2026-12-15. This public summary excludes private repository names and confidential findings. Test results are included only when independently observed or clearly labeled as historical.

## Baseline

- Inventory: 20 public repositories identified; nonpublic repository details excluded. Public default-branch trees, available READMEs and manifests were sampled; private repositories were counted from metadata only and excluded from implementation. No production or staging systems were changed.
- The profile repository is public. Its default branch is `circleci-project-setup`, not `main`. Its sole baseline commit (074dc1a) contains a CircleCI sample and no profile README.
- The reference profile uses focused repository descriptions and documents prerequisites, scenarios, run commands and reports. This portfolio takes those presentation cues without reusing its code or branding.
- A targeted scan of 268 text files from the 19 nonempty public default branches did not confirm exposed credentials. It excluded history, vendor files, lockfiles, binaries, artifacts and private contents. Public tree scans are not proof that no credentials or vulnerable dependencies exist. Check the actual publish diff and run secret and dependency checks before each release; keep raw results private.

| Existing project | Evidence and priority | Rename decision |
| --- | --- | --- |
| [demoqa-api-tests](https://github.com/Shersirotzky/demoqa-api-tests) | **High.** Newman, Postman, JSON Schema; collection and environment. Add a reproducible CI job. | Keep. |
| [Frontend challenge](https://github.com/Shersirotzky/desafio-accenture-automa-o-de-frontEnd-) | **High.** Cypress, JavaScript, Cucumber, POM and five feature files. Documented 6/6 local historical run on 2026-10-20; not a current run or CI result. | Candidate: `frontend-test-automation`; preserve shared links and check integrations first. |
| [autOrangeHRM](https://github.com/Shersirotzky/autOrangeHRM) | **Medium.** Cypress 13, one spec; checked-in dependencies, no README or CI in baseline. | Candidate: `cypress-orangehrm-e2e` after cleanup and validation. |
| [QA-bugerEats](https://github.com/Shersirotzky/QA-bugerEats) | **Study.** Cypress 9, two specs, legacy layout and checked-in dependencies. | `cypress-bugereats-e2e` fits technically; defer because GitHub Pages is enabled. |
| [cypress-do-zero-a-nuvem](https://github.com/Shersirotzky/cypress-do-zero-a-nuvem) | **Study.** Cypress 13 and workflow; upstream fork and a self-referential dependency. Preserve attribution. | Prefer an original Cypress project; do not reposition the fork as owned flagship. |
| [QAStudy](https://github.com/Shersirotzky/QAStudy) | **Study.** Cypress 9, 22 spec files counted across the tree, legacy workflow and no README at baseline. | Candidate: `qa-engineering-studies`; distinguish tutorials from original work. |
| [portifolioSher](https://github.com/Shersirotzky/portifolioSher) | **Separate website.** Static HTML/CSS, assets and license. | `qa-engineer-portfolio` is reasonable, but keep the current name because Pages is enabled. |

### Other public repositories

- **Separate product:** `hunterIA` (Next.js, TypeScript and Playwright tests; existing deployment configuration; not a standalone QA sample).
- **Web/app demos:** `Gerador-de-QR-code`, `landingoPage-ingridMKT`, `landing_page_care`, `linktree-lojaMaiaCloset`, `pathy-modaPraia`. Keep out of the QA showcase.
- **Learning/personal:** `CalculadoraDePartidasRankeadas`, `classeDeUmJogo`, `classificarNivelDoHeroi`, `desafioMarioKart`, `Pedido-de-namoro`. Retain history; no portfolio migration.
- **Empty repository:** `QA_MK_SOLUTIONS`. Retain as-is; do not pin.
- **Profile repository:** `Shersirotzky`. Maintain this README, artwork and roadmap.

## Implementation tracker

| Phase | Work | State |
| --- | --- | --- |
| 1 — Identity | Audit baseline, English profile, locally housed banner, verified LinkedIn, native contribution link | Published via [PR #1](https://github.com/Shersirotzky/Shersirotzky/pull/1). |
| 2 — Existing repos | Refresh API and UI flagship docs/CI, identify safe renames, clean legacy dependency tracking without rewriting history | Frontend update merged in [PR #1](https://github.com/Shersirotzky/desafio-accenture-automa-o-de-frontEnd-/pull/1). Local checks and [GitHub Actions static gate](https://github.com/Shersirotzky/desafio-accenture-automa-o-de-frontEnd-/actions/runs/49463399066) passed; no new Cypress run claimed. Pages-associated renames and legacy dependency remediation remain open. |
| 3 — Projects | Playwright Web and API, Cypress Web, Newman API, Appium Android, Selenium Java, Robot Framework, JMeter, QA documentation | Local implementations and first validation pass completed; public release pending. See results below. |
| 4 — Fullstack | Fictional application with Web/API/integration/a11y/performance/database layers and quality gates | Local quality gates pass. No live or organizational data; public release pending. |
| 5 — Verification | Verify local execution, GitHub runs, links, accessibility, deployment safety, secret checks and pins | Local results below. GitHub runs, publication and profile pins remain pending for new repositories. |

## Local validation snapshot

These are results from local, synthetic environments, not GitHub Actions results or production benchmarks.

| Project | Verified locally | Still to verify before publication |
| --- | --- | --- |
| Playwright Web | 12/12 browser cases (Chromium, Firefox, WebKit) | Hosted workflow |
| Cypress Web | 4/4 Node HTTP integration checks and separate Chromium UI smoke | Actual Cypress runner and hosted workflow |
| Playwright API | 5/5 REST tests and TypeScript checks | Hosted workflow |
| DemoQA API / Newman | 8 requests, 23 assertions, no failures against the local fixture | Inherited dependency advisory remediation and hosted workflow |
| Appium Android | 3/3 fixture-policy tests; Appium server and driver started locally | Build/device E2E, dependency review and hosted workflow |
| Selenium Java | 3/3 browser cases in Chrome Headless Shell | Remaining browser/CI matrix |
| Robot Framework | 4/4 API and browser cases | Hosted workflow |
| JMeter | 5 workload profiles; 2,166 loopback samples and zero errors | Hosted workflow |
| QA documentation | Structural and traceability checks passed; BDD examples documented, not executed | Review against the published reference project |
| Fullstack QA | 6/6 API/SQLite and 3/3 browser/a11y cases; 60 local performance requests, zero errors | Hosted workflow |

Unpublished projects are not presented as live repositories. Recheck dependencies and publication permissions, then publish the validated projects first and confirm their real GitHub Actions status. No repositories were deleted or had their visibility changed.

## Six target pins

1. Playwright Web Automation
2. Cypress Web Automation
3. DemoQA API Tests or Playwright API Testing (pick the one with the clearest runnable evidence)
4. Appium Mobile Automation
5. JMeter Performance Testing
6. QA Fullstack Testing

While those are validated, feature the existing DemoQA API and frontend repositories in the README. Do not use empty or unverified new repositories to fill a pin slot. To change pins: GitHub profile → **Customize your pins** → select and reorder up to six → **Save pins**.

## Release checks

Use a dedicated branch, Conventional Commits, no history rewrite, review the patch, validate links and assets, run the project locally, and verify the GitHub Actions run on the resulting commit before adding a badge. Use synthetic data and local endpoints; put the exact command, environment, date and outcome in the project. No paid integrations or existing deploy changes. Reporting checked scope and open risks is required; never equate a passing run with full coverage.
