# Feature Test Guidelines

## Purpose & Scope

- Targets the application's overall behavior through a path close to end-to-end, such as HTTP requests or the execution of CLI commands.
- Purpose: guarantee that the actual request-to-response flow — including routing, middleware, controllers, and the DB — or a command's run-to-exit-status behavior and side effects (DB updates, output content, etc.) behave as users expect.
- **[Required]** Delegate branch coverage and boundary-value verification of individual logic to unit tests; feature tests focus on the happy path and representative error cases (e.g., typical error responses or a command's abnormal exit).

## Topic Guidelines

- [Validation Testing](./VALIDATION.md)
- [Authorization Testing](./AUTHORIZATION.md)

## Authorization Testing

For the division of responsibility, see [Authorization Testing](./AUTHORIZATION.md). Here, check that the routes use the authorization decisions correctly. Cover the decisions in [unit tests](./UNIT_TEST.md#authorization-testing), and do not repeat that coverage here.

- **[Required]** Send the requests in the following table to the target routes, and check the results (an exception to "focus on the happy path and representative error cases"). Make the test fail when a route is added but is not included in the tests.

| Request to send | Target routes | What to check | Errors it finds |
| --- | --- | --- | --- |
| Without login | Every route that requires login | It gets the response that the authentication method gives (in Laravel, by default a redirect to the login page or 401) | Missing authentication |
| Allowed (choose one for each route) | Every route that requires login, and routes that have a condition that causes a rejection | It is not rejected | A wrong operation name or decision class |
| Differs from the request above in only one condition, and the specification rejects it | Routes that have a condition that causes a rejection | It is rejected (in Laravel, with 403 by default) | Missing authorization, or a wrong operation name, decision class, or target |
| Allowed, and outputs data (lists, searches, files such as CSV). Send one for each kind of user whose visible data differs (including users who are not logged in) | Routes where the data a user may see differs by user (including routes that do not require login) | The output does not contain data the user must not see, and contains data the user may see | Missing filters |

- **[Required]** Change the conditions (the role, whether the user is the owner, the state of the target, etc.) one at a time. Even when several values are rejected, check only one representative value for each condition.
  - For the role, among the roles for which the request is rejected, prefer one that can perform other operations, so that a wrong operation name is found.
  - For an operation whose conditions differ by role, choose an allowed request for each set of conditions.
- **[Required]** When the authentication response is the same as an authorization rejection (both are 403, etc.), also check that authentication is applied to the route, because the response alone does not show that authentication is missing.

## What Feature Tests Do Not Check

- **[Required]** Do not treat a test that searches the response HTML for fragments of a script (function names, conditions, event names, etc.) as a check of the script's behavior. Such a test does not run the script: it passes when the script is broken and fails when the script is only rewritten. Check the script's logic with [JavaScript unit tests](./UNIT_TEST.md#frontend-script-tests), and the browser and the server working together with [E2E tests](./E2E_TEST.md).
- What the server outputs for the script (the values of data attributes and JSON) is the server's behavior. It may be checked in feature tests.

(Other feature test guidelines will be described here.)
