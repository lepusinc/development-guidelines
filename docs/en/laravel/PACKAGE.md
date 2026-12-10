# Package Development

This document defines guidelines for Laravel packages developed with Orchestra Testbench (packages that have a `workbench/` directory).

## Factories

- **[Required]** Put the package's model factories in `workbench/database/factories/` (namespace `Workbench\Database\Factories`, registered in `autoload-dev` of `composer.json`), where Testbench places them. Do not create another place for factories (such as `tests/Factories/`).
