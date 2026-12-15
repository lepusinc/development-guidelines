# Authorization Testing

- **[Required]** Cover authorization decisions (which role can perform which operation) exhaustively in unit tests of the class that holds the decisions (in Laravel, a Policy). Check both allowed and denied results for every role and every operation. When a decision also depends on conditions other than the role (whether the target is a corporation, etc.), check those branches too.
- **[Required]** Check a decision by calling it through the entry point the application actually uses (in Laravel, `$user->can()` or `Gate`). Calling the method directly skips the preliminary check (in Laravel, `before()`) and can give a different result from the real one.
- **[Required]** Take the roles from the application's definition (an enum, etc.). Make the test fail when a role is added but not sorted into allowed or denied.
- **[Required]** Check that authorization is applied to a route in feature tests that send real requests. Send the same request with only the role changed, and check the following.
  - A role that cannot perform the operation gets 403. If there is a role that cannot perform this operation but can perform others, choose that role, so that a wrong operation name is found.
  - A role that can perform the operation does not get 403. Whether the operation succeeds is checked in that feature's own feature tests.
  - For an operation whose result also depends on a condition other than the role (whether the user is the owner, etc.), also send the same request with only that condition changed, and check both that it gets 403 and that it does not. For an operation that every role can perform, do only this check, instead of changing the role.
- **[Required]** The authorization tests cover every route that requires login. Exclude a route that does no authorization, with a reason. Make the test fail when a route is added but is neither covered nor excluded.
