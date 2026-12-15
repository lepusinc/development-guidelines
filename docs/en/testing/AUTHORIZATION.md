# Authorization Testing

- **[Required]** Check in unit tests that the authorization decisions are correct, and in feature tests that the routes use those decisions correctly. Divide the checks as in the following table.

| What to check | Unit test | Feature test |
| --- | --- | --- |
| The result (allowed or denied) for every combination of role and operation | ○ | |
| Branches on conditions other than the role (whether the user is the owner, the state of the target, etc.) | ○ | |
| A newly added role is sorted into allowed or denied | ○ | |
| Authorization is not missing from a route | | ○ |
| The operation name and the class that holds the decision (in Laravel, the Policy) are the right ones | | ○ |
| The right target is passed to the decision | | ○ |
| A request without login is rejected | | ○ |
| Output such as lists and CSV files does not contain data the user must not see | | ○ |
| A newly added route is not left out of the tests | | ○ |

For how to write each kind of test, see the following.

- [Unit tests](./UNIT_TEST.md#authorization-testing)
- [Feature tests](./FEATURE_TEST.md#authorization-testing)
