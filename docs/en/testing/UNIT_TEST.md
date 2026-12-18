# Unit Test Guidelines

## Purpose & Scope

- Targets the smallest units of logic — functions, methods, classes, etc.
- Purpose: verify logic branches, boundary values, and error paths quickly and exhaustively.
- **[Recommended]** Minimize dependencies on out-of-process resources (DB, HTTP, external APIs). Replace unavoidable dependencies with mocks or stubs.
- **[Required]** Because unit tests run fast and cheaply verify large numbers of input combinations, branch and pattern coverage is unit tests' responsibility.

## Topic Guidelines

- [Validation Testing](./VALIDATION.md)
- [Authorization Testing](./AUTHORIZATION.md)
- [Testing Domain Logic](../DOMAIN_LOGIC.md#3-testing) (separate I/O from logic and test the logic without I/O)

## Authorization Testing

For the division of responsibility, see [Authorization Testing](./AUTHORIZATION.md).

- **[Required]** Cover authorization decisions (which role can perform which operation) exhaustively in unit tests of the class that holds the decisions (in Laravel, a Policy). For every combination of role and operation, check that the result (allowed or denied) matches the specification. When a decision also depends on conditions other than the role (whether the target is a corporation, etc.), check those branches too.
- **[Required]** Check a decision by calling it through the entry point the application actually uses (in Laravel, `$user->can()` or `Gate`). Calling the method directly skips the preliminary check (in Laravel, `before()`) and can give a different result from the real one.
- **[Required]** Take the roles from the application's definition (an enum, etc.). Make the test fail when a role is added but not sorted into allowed or denied.

## Frontend Script Tests

How to split frontend scripts so that they can be tested is in [Frontend Script](../FRONTEND_SCRIPT.md).

- **[Required]** Unit-test the logic of frontend scripts (calculations, input checks, state decisions) with a JavaScript test runner, and run the tests in the pull request's CI. Cover the branches and boundary values here, not in E2E tests.
- **[Recommended]** When adding a JavaScript test runner to a project, use Vitest. A project that already uses Jest may keep it.
- **[Required]** Call the logic directly, with plain values as arguments. Do not build a DOM to test the logic.
- **[Required]** Check the DOM side (reading values from the DOM and reflecting the result) with a DOM implementation for tests such as jsdom: build the minimum HTML the function needs, call the function, and check the DOM after it (the text shown, whether a button is disabled, etc.). Do not repeat the logic's branches here; check that each kind of result is reflected.
- **[Required]** Replace what jsdom cannot run or what goes outside the page (confirmation dialogs such as `window.confirm`, `fetch`, the current time) with stubs, and check what was passed to them.

## Format & Parsing Tests

- **[Recommended]** When testing formats such as CSV or API responses, prepare a Fixture and assert that the output matches it.
- **[Recommended]** When testing parsing, also prepare a Fixture and use it as the input.
