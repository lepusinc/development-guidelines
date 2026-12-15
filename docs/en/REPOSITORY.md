# Repository

This document defines framework-independent guidelines for the role of a repository and how to create one. How to apply them in Laravel is in "2. Queries" of [Eloquent Model](./laravel/ELOQUENT.md).

A repository is an abstraction layer that keeps business processes from depending on how data is fetched or saved (an ORM, SQL, an external API, etc.). Fetching and saving the data itself is done by whatever plays the role of the DAO (for example, Eloquent in Laravel).

- **[Required]** Create a repository only when business processes must not depend on how data is fetched or saved (they are used from a package that does not depend on the framework, the place where data is saved is swapped, etc.). Otherwise, use the DAO directly.
- **[Required]** Define a repository as an interface. Do not use the DAO's types (ORM models, query builders, etc.) in its arguments and return values. If they are used, the caller depends on the DAO, and the repository is not an abstraction layer.
