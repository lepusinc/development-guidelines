# Eloquent Model

This document defines guidelines for designing and implementing Eloquent models and queries in Laravel applications.

## 1. Type Safety

- **[Mandatory]** For values stored as specific strings in DB columns, such as `type` or `status`, create a dedicated Enum and configure a cast. The model holds the value as the Enum (do not compare or pass it around as a raw string).

## 2. Queries

Put query building and execution in the following places.

| What to put | Where to put it |
| --- | --- |
| Conditions, orderings, and aggregation on one table | The Builder of that table's model |
| A condition that spans other tables | The Builder on the depending side (it delegates to the Builder on the side it depends on) |
| A query that chains Builder methods | A Builder method with a meaningful name, or the caller |
| Code that chooses a condition based on another feature's type | That feature's loading class |
| Query execution (`get()`, `lazy()`, etc.) | The caller (the connector in [Service](./SERVICE.md), etc.). A loading class executes its queries itself |
| Pagination (`paginate()`) | The controller |

- **[Required]** In Laravel, Eloquent models and Builders play the role of the DAO. Normally, use models and Builders directly. Create a repository only when the conditions in [Repository](../REPOSITORY.md) apply. Inside its implementation too, use Builder methods for conditions and orderings.
- **[Required]** An existing repository that returns a `Builder` is not an abstraction layer. You may keep using it, but do not add new methods to it; write them in the Builder.
- **[Mandatory]** A Builder (and any scopes) must be limited to building queries only for its own table. If queries for related tables are needed, delegate to that table's Builder.
- **[Required]** Do not define scopes in model classes. Instead, create a dedicated Builder class and define them there.
- **[Mandatory]** Put query building (conditions, aggregation, ordering, etc.) in a Builder, not in model methods. This applies not only to scopes: do not build queries inside ordinary model methods either. However, a model that already uses scopes may define conditions and orderings on its own table as scopes (see the rule below on defining a condition or an ordering as a method on the Builder).
- **[Mandatory]** Put a condition in the Builder of the model whose table the condition applies to (for a model that already uses scopes, its scopes are also allowed). Do not write conditions on a child table in the parent model (e.g. conditions on the child `children` table belong in the Builder of the child `ChildModel`, not in the parent `ParentModel`).
- **[Required]** When narrowing down children from a parent, call the Builder methods through the relation with method chaining. Group combined conditions into a Builder method with a meaningful name (for a model that already uses scopes, a scope is also allowed).

```php
// Bad: a method of the parent model builds conditions on the child table
class ParentModel extends Model
{
    public function activeChildren(): HasMany
    {
        return $this->children()
            ->where('status', ChildStatus::Active)
            ->whereNull('archived_at');
    }
}

// Good: conditions on the child table are grouped in the child model's Builder
class ChildModelBuilder extends Builder
{
    public function active(): static
    {
        return $this->where('status', ChildStatus::Active)
            ->whereNull('archived_at');
    }
}

// The child model returns that Builder from newEloquentBuilder()
class ChildModel extends Model
{
    public function newEloquentBuilder($query): ChildModelBuilder
    {
        return new ChildModelBuilder($query);
    }
}

// Caller: call through the relation with method chaining
$children = $parent->children()->active()->get();
```

- **[Required]** As a rule, define a condition or an ordering as a method on the Builder of the model whose table it applies to, and use that method. However, if the model already uses scopes, as an exception to "Do not define scopes in model classes", use its existing scopes and you may also define new conditions as scopes. Consider migrating to a custom Builder as a refactoring. In either case, do not rewrite a condition with the same meaning as an existing one (a Builder method or a scope) with `where()` or `orderBy()`, and do not define it again elsewhere. The same applies inside `whereHas()` and similar closures: use the related model's Builder methods (or scopes).

```php
// Bad: conditions that already exist as a scope or a Builder method are rewritten with where()
ParentModel::query()
    ->where('status', ParentStatus::Active)
    ->whereHas('children', fn ($query) => $query
        ->where('status', ChildStatus::Active)
        ->whereNull('archived_at'));

// Good: use the scope already defined on ParentModel (scopeActive()) and
// the method on ChildModel's Builder (active())
ParentModel::query()
    ->active()
    ->whereHas('children', fn ($query) => $query->active());
```

- **[Required]** When a Builder method or a scope needs the table name on a column (for example, because the query joins a table that has a column with the same name), add it with `qualifyColumn()` (`$this->qualifyColumn()` in a custom Builder, `$query->qualifyColumn()` in a scope). Do not write the table name as a string (`'histories.created_at'`): the table name would be held in another place besides the model.
- **[Required]** Do not join a related table to filter or aggregate by it. Go through the relation (`whereHas()`, `withSum()`, `withCount()`, `withExists()`, etc.) and use the related model's Builder methods (or scopes) inside the closure. A join holds the table names and the join condition in another place besides the relation, and the conditions on the related table cannot be kept in that model's Builder.
- **[Conditional]** A join is allowed only when the query cannot be written through relations, or when a measured performance problem requires it. Write the reason in a comment.

```php
// Bad: joins with string table names and writes the conditions on both tables as strings;
// the joined model's global scopes (such as SoftDeletes) are not applied either
History::query()
    ->join('accounts', 'accounts.id', '=', 'histories.account_id')
    ->whereIn('accounts.owner_id', $ownerIds)
    ->where('histories.type', HistoryType::Cashback)
    ->groupBy('histories.account_id')
    ->selectRaw('histories.account_id, sum(histories.amount) as total');

// Good: start from the model whose rows you need, aggregate through the relation,
// and use each model's Builder methods
Account::query()
    ->ownerIdIn($ownerIds)
    ->whereHas('histories', fn (HistoryBuilder $query) => $query->cashback())
    ->withSum(['histories as cashback_total' => fn (HistoryBuilder $query) => $query->cashback()], 'amount');

// Good: the table name comes from the model
public function createdBetween(CarbonInterface $start, CarbonInterface $end): static
{
    return $this->where($this->qualifyColumn('created_at'), '>=', $start)
        ->where($this->qualifyColumn('created_at'), '<', $end);
}
```

- **[Required]** Builder methods do not take types from other namespaces (enums, etc.) as arguments, so that the Builder does not depend on the features in those namespaces. A Builder method may take only types from its own namespace and from namespaces that the Builder's feature depends on. Code that chooses a condition based on another feature's type belongs in that feature's loading class. This class chooses and calls Builder methods, executes the query, and returns the data. The condition itself belongs in a Builder method.
- **[Required]** Do not create classes that only build queries, other than Builders. Have one Builder per table. For a condition that spans other tables, the Builder on the depending side (the side that uses the other feature) delegates to the Builder on the side it depends on.
- **[Mandatory]** A method that builds a query returns it as a `Builder` (not a materialized `Collection` or `LengthAwarePaginator`). To paginate, the controller calls `paginate()` on the `Builder` it receives. Do not create separate methods for the same query, one that calls `get()` and one that calls `paginate()`. A loading class is not covered by this rule, because it executes the query and returns the data.

  Reason: the two versions differ only in what is called after the query is built; the building is the same. With separate methods, every change to a condition has to be made in both, and one of them gets missed. The reason for paginating in the controller is in "1. Separate I/O from Logic" of [Domain Logic](../DOMAIN_LOGIC.md).

```php
// Bad: separate methods, one that calls get() and one that calls paginate()
class HistoryBuilder extends Builder
{
    public function getByParams(array $params): Collection
    {
        return $this->matching($params)->get();
    }

    public function paginateByParams(array $params, int $perPage): LengthAwarePaginator
    {
        return $this->matching($params)->paginate($perPage);
    }
}

// Good: it only builds the query and returns it as a Builder
class HistoryBuilder extends Builder
{
    public function matching(array $params): static
    {
        // ...
    }
}

// The controller: paginates
$histories = History::query()->matching($params)->paginate($perPage);

// The connector: uses every row of the same query
$histories = History::query()->matching($params)->get();
```

## 3. Collections

- **[Required]** When implementing custom logic that involves multiple models, create a custom collection and implement the logic there. This is limited to logic that can be fully contained within the collection's models (delegation to other service classes is not allowed; delegation to related models or Eloquent collections is acceptable).

## 4. Responsibility & Design

- **[Mandatory]** Using service classes in models or custom collections is strictly prohibited. It violates the boundaries of the ORM layer.
- **[Mandatory]** Stateful values on a model must not be settable directly from outside. Define dedicated methods for state transitions. The general principle is in [Domain Model (Entities)](../DOMAIN_MODEL.md). In Eloquent, apply it as follows.
  - Do not include state-related attributes (statuses such as `status`, results, active flags, timestamps that accompany a state change, etc.) in `$fillable`. They must not be settable via `create()` / `fill()` / `update()`.
  - Removing an attribute from `$fillable` does not prevent assignments like `$model->status = ...`. Do not assign state-related attributes from outside the model (services, controllers, etc.).
  - Accept values that accompany a state change (e.g. `requested_at`) as arguments of the dedicated state-transition method.
  - Do not bypass this protection to write state-related attributes with `forceFill()`, `unguard()`, the query builder's `insert()`, or similar. Even when a record must start in a later state, as in data migration or test data creation, create it first and then call the dedicated methods in order to reach that state.
  - When the current preconditions would reject a past transition (for example, in a data migration, a condition that held at the time no longer holds), a dedicated method for restoring a past state may be placed on the model. That method validates the state and values it receives. Even in this case, writing from outside with `forceFill()` and the like is not permitted.
  - In a data migration, when the side effects tied to creating a model or changing its state (notifications, emails, etc. triggered by Observers or events) must not happen, suppress them on the migration side (`Model::withoutEvents()`, etc.). Write the scope of what is suppressed in the migration's design. Check that necessary work done in model events (such as assigning a UUID) is not suppressed together.
  - When a query builder bulk update (`update()`) changes state-related columns, encapsulate it inside a dedicated method of the model, custom collection, or Builder. Bulk updates do not fire model events (`updating` / `updated`, etc.), so Observer side effects ([7. Model Events](#7-model-events)) and audit logs are not executed. For state changes that need them, do not use a bulk update; change each model through its dedicated method.

```php
// Bad: a service sets the state and its accompanying value directly
$batch->status = BatchStatus::InProgress;
$batch->requested_at = now();
$batch->save();

// Good: the model's dedicated method checks the transition and records the accompanying value
$batch->markRequested(now());
```

## 5. Security

- **[Mandatory]** Do not use `$guarded = []`. Explicitly whitelist mass-assignable attributes using `$fillable`.
- **[Required]** Decide `$fillable` by the attributes that production code mass-assigns (`create()`, `fill()`, `update()`). Do not add attributes only so that tests can build models from an array (UUIDs used as route keys, foreign keys, timestamps, etc.). In tests, build models with factories or by setting the properties directly (`forceFill()` is also fine, except for state-related attributes; see "4. Responsibility & Design").

  Why: `$fillable` decides which attributes mass assignment may overwrite. When a route key or a foreign key is in it, a later change that passes the input to `fill()` as is can overwrite it.

- **[Mandatory]** Do not use a sequential primary key as the route key. Exposing sequential IDs in URLs risks enumeration attacks. Use `getRouteKeyName()` to return a non-guessable value such as a UUID as the route key.
- **[Required]** Exclude attributes that must not be exposed during serialization (e.g., passwords) using `$hidden`.

## 6. Performance

- **[Required]** When accessing relations, use `with()` for eager loading to prevent N+1 query problems.
- **[Required]** Do not set default eager loading via `$with`. Unlike `with()`, which is called explicitly per query, `$with` triggers implicit eager loading on every model retrieval — executing additional `WHERE IN` queries for each relation regardless of whether the relation data is needed, which adds unnecessary query overhead.

## 7. Model Events

- **[Required]** Centralize side effects tied to model lifecycle events (e.g., sending notifications, logging) in an Observer. Do not write them directly in the model.

## 8. Configuration

- **[Mandatory]** When using non-incrementing primary keys such as UUIDs, explicitly set `$incrementing = false` and `$keyType = 'string'`.
- **[Required]** Use the `SoftDeletes` trait for models that require soft deletion.

## 9. Casts

- **[Required]** Make a cast that has nothing specific to one feature a general-purpose cast. Name it without the feature (including its exception messages), put it where it does not depend on any feature, and take what can differ between uses (a currency, a scale, etc.) as a cast parameter, with a default for when it is omitted.

```php
// Bad: a cast for one feature, although it only converts an integer to Money and back
'total_amount' => ReportMoney::class,

// Good: a general-purpose cast; the currency is a parameter (JPY when omitted)
'total_amount' => MoneyCast::class . ':JPY',
```

## 10. Relationships

- **[Mandatory]** When defining a `belongsToMany()` relationship whose pivot table follows a domain-specific naming convention (i.e., not alphabetical order), explicitly pass the pivot table name as the second argument. Laravel resolves pivot table names alphabetically by default, so omitting the argument will result in the wrong table being referenced.

```php
// Laravel defaults to alphabetical order: http_communication_payment
// Domain-specific order requires explicit declaration:
public function httpCommunications(): BelongsToMany
{
    return $this->belongsToMany(HttpCommunication::class, 'payment_http_communication');
}
```
