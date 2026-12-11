# Package Development

This document defines guidelines for Laravel packages developed with Orchestra Testbench (packages that have a `workbench/` directory).

## Factories

- **[Required]** Put the model factories that the package's own tests use in `workbench/database/factories/` (namespace `Workbench\Database\Factories`, registered in `autoload-dev` of `composer.json`), where Testbench places them. Do not create another place for factories (such as `tests/Factories/`). Factories offered to the tests of the applications that use the package are out of scope: `autoload-dev` is not loaded there.
