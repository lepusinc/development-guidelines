# E2E Test Guidelines

## Purpose & Scope

- Targets the deployed application, operated from outside through a real browser.
- Purpose: check what can only be checked in a browser, and that the frontend and the server work together.
- **[Required]** Limit E2E tests to the following.

| What to check | Examples |
| --- | --- |
| What only a browser shows | Moving between screens and redirects, checks the browser itself does (HTML `required`, etc.), showing or hiding parts of a screen by state |
| The frontend and the server working together | The total the script shows on the screen matches the confirmation page and the finalized result the server builds; the script reads the values the server passes (data attributes, JSON) correctly |

- **[Required]** Do not repeat in E2E tests what unit tests or feature tests cover: the branches and boundary values of logic (including frontend scripts), validation rules, combinations of authorization, and the state saved in the DB. For each combination of the frontend and the server, check one representative case.
- **[Required]** Check what the user sees on the screen. Do not check internal state (DB values, API responses) in E2E tests; check it in feature tests.
- **[Required]** Move cases that depend on the current time, or that need a result only an external service can produce, to a lower layer (unit or feature tests), where these can be fixed or replaced.

## Where and How to Run

- **[Required]** Run E2E tests against a deployed environment (a testing or staging environment), after deploying to it. Do not start the application inside the pull request's CI to run browser tests (Laravel Dusk, etc.). In the pull request's CI, cover the logic with unit tests, including [JavaScript unit tests](./UNIT_TEST.md#frontend-script-tests).
- **[Recommended]** Use Playwright to write E2E tests.
- **[Required]** Create the state a test needs by loading test data into the environment. Do not build it by operating other screens in the test (see "Test Data" in [Testing Guidelines](./README.md#test-data)).
- Which E2E cases are run by hand instead of automated, and how the results are recorded in the test-management tool, are defined by the team's QA process, not by these guidelines.
