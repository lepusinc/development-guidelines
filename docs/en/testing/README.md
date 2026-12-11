# Testing Guidelines

This document defines guidelines for writing test code in our projects.

## Test Types

Our projects primarily write the following types of tests.

- [Unit Test](./UNIT_TEST.md)
- [Feature Test](./FEATURE_TEST.md)

See the linked documents above for detailed guidelines on each test type.

## Test Data

- **[Recommended]** For data broadly reused across tests — master data, configuration, user data, etc. — create and reuse a Mother.

## What Not to Test

- **[Required]** Do not write tests that only confirm that the framework rolls back a transaction (for example, making a write fail with a database trigger and checking that nothing remains). Rolling back is the framework's work, and such tests often rely on database features that differ from production. When the specification requires that nothing remains after a failure, confirm it in a feature test, with one representative operation.
- **[Recommended]** Do not test parts that only call an already-tested library either (see "3. Testing" in [Domain Logic](../DOMAIN_LOGIC.md#3-testing)).
