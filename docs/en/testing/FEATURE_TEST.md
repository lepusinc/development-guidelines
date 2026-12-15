# Feature Test Guidelines

## Purpose & Scope

- Targets the application's overall behavior through a path close to end-to-end, such as HTTP requests or the execution of CLI commands.
- Purpose: guarantee that the actual request-to-response flow — including routing, middleware, controllers, and the DB — or a command's run-to-exit-status behavior and side effects (DB updates, output content, etc.) behave as users expect.
- **[Required]** Delegate branch coverage and boundary-value verification of individual logic to unit tests; feature tests focus on the happy path and representative error cases (e.g., typical error responses or a command's abnormal exit).

## Topic Guidelines

- [Validation Testing](./VALIDATION.md)
- [Authorization Testing](./AUTHORIZATION.md)

(Other feature test guidelines will be described here.)

## Authorization Testing

For the division of responsibility, see [Authorization Testing](./AUTHORIZATION.md).

- **[Required]** Check that the correct authorization is applied to each route by sending real requests. Cover the authorization decisions in [unit tests](./UNIT_TEST.md#authorization-testing), and do not repeat that coverage here.
- **[Required]** Cover every route that requires login (an exception to "focus on the happy path and representative error cases"). Make the test fail when a route is added but is not included in the tests.
- **[Required]** For each route, choose one request that is allowed, and check that it is not rejected. Then, for each condition the decision uses (the role, whether the user is the owner, the state of the target, etc.), send a request that differs only in that condition and that the specification rejects, and check that it is rejected (in Laravel, with 403 by default). Skip this check for a condition whose change does not cause a rejection (for example, the role, for an operation that every role can perform under the same conditions).
  - When changing the role, among the roles for which the request is rejected, prefer one that can perform other operations, so that a wrong operation name is found.
  - For an operation whose conditions differ by role, choose an allowed request for each set of conditions.
- **[Required]** Also send a request without login to every route that requires login, including routes that every logged-in user can use, and check that it gets the response that the authentication method gives (in Laravel, by default a redirect to the login page or 401). When the authentication response is the same as an authorization rejection (both are 403, etc.), the response alone does not show that authentication is missing, so also check that authentication is applied to the route.
- **[Required]** For a route where the data a user may see differs by user (lists, searches, file output such as CSV), check that the result does not contain data the user must not see, and that it contains data the user may see. Because the user is allowed to use the route, checking only whether requests are rejected does not find missing filters.
