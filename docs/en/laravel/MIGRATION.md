# Migration

This document defines guidelines for creating migration files in Laravel applications.

## 1. Safety

- **[Mandatory]** Always implement `down()` that fully rolls back the changes made in `up()`. Write `down()` to be symmetric with `up()`.
- **[Mandatory]** When dropping columns or tables, include the corresponding model and relation changes in the same PR.
- **[Mandatory]** Write only schema changes (DDL) in migration files. Do not write data changes (DML: inserts, updates, deletes) in them. This includes a one-time backfill tied to a schema change, and a dedicated DML-only migration file. Migrations run once in every environment, all pending ones together. A data change written there cannot have its target rows or its result checked before and after it runs, and cannot be resumed from the middle when it fails. Change data by the following means instead.
  - Correcting, migrating, or backfilling existing data: use SQL run separately from migrations, or a dedicated command or program (e.g., an Artisan command).
  - Repeatable reference data: use Seeders.
- **[Mandatory]** When adding a NOT NULL column to an existing table whose existing rows need a value per row, stage the change: (1) in a migration, add the column as nullable or with a `DEFAULT` value; (2) fill the existing rows (backfill) outside migration files, with SQL run separately or a dedicated command or program (see the rule above); (3) in a later migration, change the column to NOT NULL if (1) added it as nullable, and drop the `DEFAULT` if (1) set it only as a temporary value. Keep a `DEFAULT` that the column needs permanently, such as the one on a permission or status flag column (see below). Release (3) after (2) has finished in every environment. `migrate` runs all pending migrations together, so (1) and (3) cannot go in the same release.
  - From the release that contains (1), the application sets this column on every row it creates. If the value depends on other columns, the application also keeps it in step when it updates a row. Do (2) and (3) only after no version of the application that does not set this column is still running. A row that such a version creates after (2) is left NULL, which makes (3) fail, or is left with the `DEFAULT` value instead of its own value. After (3), inserts from such a version fail unless the column still has a `DEFAULT`.
  - Keep the same order in an environment that applies several releases at once or is restored from an old backup: apply the migrations up to (1), do (2), and then apply (3). A new environment with no rows does not need (2).
  - This rule applies to tables that have been released to production. For a table that has not been released to production yet, the NOT NULL column may be added in a single migration. If the table has rows in a development or staging environment, delete them before applying the migration, with SQL run separately, not in the migration file.
- **[Mandatory]** Changes that affect backward compatibility, such as adding or removing `nullable()`, should be split into staged migrations considering the deployment order.
- **[Mandatory]** Never edit a migration file that has already been executed in production. Create a new migration file if changes are needed.
- **[Mandatory]** Set `default(false)` / `default(0)` on permission and status flag columns such as `is_admin` and `is_active`. Designing with no permissions by default prevents unintended privilege escalation.
- **[Required]** Use `dateTime()` instead of `timestamp()` for date/time columns. `timestamp()` in MySQL causes UTC conversion issues and the year-2038 problem, while `dateTime()` is safely mapped to the appropriate type for each DB by Laravel's schema builder.

## 2. Performance

- **[Required]** When adding a foreign key constraint, add an index to the target column.
- **[Conditional]** When modifying tables with large amounts of data, implement with lock time in mind.

## 3. Maintainability

- **[Required]** Avoid using the `ENUM` type; use `string` or integer columns with constants instead. `ENUM` requires an `ALTER TABLE` to add or remove values, which may involve table recreation in some databases and results in high change costs.

## 4. Naming Conventions

- **[Mandatory]** Use snake_case consistently for table names and column names (e.g., `user_profiles`, `created_at`).
- **[Mandatory]** Match the naming pattern of existing migration files.
- **[Mandatory]** Follow the `YYYY_MM_DD_HHMMSS_<verb>_<table_name>_table.php` format for file names (e.g., `2024_01_15_093000_create_users_table.php`).
- **[Mandatory]** Prefix with a verb that describes the action: `create_` / `add_` / `remove_` / `rename_` / `drop_`.
- **[Conditional]** Name pivot tables in singular form, placing the table name of the entity that is the subject of the relationship (the more domain-specific, lower-abstraction entity) first (e.g., the pivot table for `payments` and `http_communications` is `payment_http_communication`). Note that Laravel's `belongsToMany()` resolves pivot table names alphabetically by default; when following this domain-specific naming convention, explicitly pass the table name as the second argument (e.g., `belongsToMany(HttpCommunication::class, 'payment_http_communication')`).

## 5. Idempotency

- **[Mandatory]** Verify that you are not attempting to recreate columns or indexes that already exist.

## 6. Portability

- **[Required]** Avoid writing in a way that depends on a specific DB software.
