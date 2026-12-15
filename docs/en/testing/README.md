# Testing Guidelines

This document defines guidelines for writing test code in our projects.

## Test Types

Our projects primarily write the following types of tests.

- [Unit Test](./UNIT_TEST.md)
- [Feature Test](./FEATURE_TEST.md)

See the linked documents above for detailed guidelines on each test type.

## Test Data

- **[Recommended]** For data broadly reused across tests — master data, configuration, user data, etc. — create and reuse a Mother.
- **[Mandatory]** When a test needs, as its precondition data, a result that another feature saves (a finalized total, a published document, etc.), create that result directly and save it. Do not run the other feature's processing (its create, finalize, or publish services, etc.) to build the precondition data. If the other feature's processing has an error, the result of the test you actually want to check can no longer be trusted. Set the state with the entity's dedicated methods.

## What Not to Test

- **[Required]** Do not write tests that only confirm that the framework rolls back a transaction (for example, making a write fail with a database trigger and checking that nothing remains). Rolling back is the framework's work, and such tests often rely on database features that differ from production. When the specification requires that nothing remains after a failure, confirm it in a feature test, with one representative operation.
- **[Recommended]** Do not test parts that only call an already-tested library either (see "3. Testing" in [Domain Logic](../DOMAIN_LOGIC.md#3-testing)).
- **[Recommended]** Check the behavior of a shared mechanism (a part of a shared package, etc.) once, in that mechanism's own tests. In the tests of the code that uses the mechanism, check only what that code adds. Do not check the mechanism's behavior (rolling back a transaction, etc.) again in the tests of the code that uses it. Checking the same behavior many times only adds tests and does not find more errors.
