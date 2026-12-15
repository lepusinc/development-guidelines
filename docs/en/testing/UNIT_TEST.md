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

## Format & Parsing Tests

- **[Recommended]** When testing formats such as CSV or API responses, prepare a Fixture and assert that the output matches it.
- **[Recommended]** When testing parsing, also prepare a Fixture and use it as the input.
