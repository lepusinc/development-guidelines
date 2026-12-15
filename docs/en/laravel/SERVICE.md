# Service

This document defines guidelines for designing the service layer in Laravel applications.

## Fetching Query Results

- **[Mandatory]** Whether to use `->get()` (fetch all) or `->paginate()` (fetch paginated) is decided by the caller (e.g., the controller). Do not provide separate "paginated" and "non-paginated" methods in the repository/service layer; instead, expose a single query-building method that returns a `Builder` (not a materialized `Collection` or `LengthAwarePaginator`), and let the caller call `->get()` or `->paginate()` on it. This rule applies equally to the [Repository](./REPOSITORY.md) layer.

```php
// ❌ Wrong: duplicating a get() version and a paginate() version as separate methods
interface FooRepositoryInterface
{
    public function findByParams(array $params): Collection;
    public function findByParamsWithPaginator(array $params, int $limit): LengthAwarePaginator;
    public function buildQueryByParams(array $params): Builder;
}

class FooRepository implements FooRepositoryInterface
{
    public function findByParams(array $params): Collection
    {
        return $this->buildQueryByParams($params)->get();
    }

    public function findByParamsWithPaginator(array $params, int $limit): LengthAwarePaginator
    {
        return $this->buildQueryByParams($params)->paginate($limit);
    }

    public function buildQueryByParams(array $params): Builder
    {
        // ...
    }
}

// ✅ Correct: only expose query building; let the caller decide get() vs. paginate()
interface FooRepositoryInterface
{
    public function buildQueryByParams(array $params): Builder;
}

class FooRepository implements FooRepositoryInterface
{
    public function buildQueryByParams(array $params): Builder
    {
        // ...
    }
}

// The caller (e.g., the controller) decides
$query = $repository->buildQueryByParams($params);
$items = $query->paginate($perPage); // or $query->get();
```

Why:

- A `->get()` version and a `->paginate()` version differ only in what is called after the query is built — the query-building logic itself is identical. Duplicating this as separate methods means every time a condition is added or changed, both methods must be updated in sync, which is a breeding ground for bugs where only one of them gets fixed.
- Whether pagination is needed, and at what page size (`per_page`), is inherently a concern of the request (the screen or API use case), not a concern of the repository/service layer, whose responsibility is data retrieval logic. To avoid mixing layer responsibilities, this decision is left to the caller.

## Load, Process, Save

The general principle is in [Domain Logic (Load, Process, Save)](../DOMAIN_LOGIC.md). In Laravel, apply it as follows.

- **[Required]** Place each role as follows.
  - Load: put query building in Builder methods ([Eloquent Model](./ELOQUENT.md), "2. Query Builder") or in a repository. Return the built query as a `Builder`, and let the connector execute it (`get()`, `lazy()`, `paginate()`, etc.), as in "Fetching Query Results" above.
  - Process: put logic that is fully contained within one model's data in a method of that model. Put logic that is fully contained within a collection's models in a custom collection ([Eloquent Model](./ELOQUENT.md), "3. Collections"). Put everything else (for example, building a result from several kinds of data) in a class that does not run queries.
  - Save: a class dedicated to saving. Change state columns through the model's dedicated methods before saving. Do not write state columns directly with `forceFill()` or similar ([Eloquent Model](./ELOQUENT.md), "4. Responsibility & Design").
  - Connector (the control side): the service class called from the controller, the command, or the job. It connects the three roles and owns `DB::transaction()`, locks, `event()`, and loops. Do not put logic in it. Which service opens which transaction is in "Transactions" below.
- **[Mandatory]** Do not call `Model::query()`, relation queries (`$model->children()->...`), `DB::`, `config()`, or settings helpers inside "process". Pass loaded models, collections, and values as arguments. Reading a relation as a property (`$model->children`) is allowed. "Process" does not depend on whether the relation was loaded in advance (use `with()` on the query-building side to prevent N+1, following [Eloquent Model](./ELOQUENT.md), "6. Performance").
- **[Required]** In unit tests of "process", set all the data it reads on the models before calling it (attributes, and relations via `setRelation()`), so that the test runs without DB access. Do not let the test depend on lazy loading.
- **[Required]** Do not call `now()` inside "process". Receive the time as an argument.

```php
// ❌ Wrong: the chunk closure runs queries, decides, and builds DTOs all at once
Investor::query()->completed()->chunkById(100, function ($investors) use (&$reports, $query) {
    $groups = (clone $query)->whereIn('investor_id', $investors->pluck('id'))->get()->groupBy('investor_id');
    foreach ($investors as $investor) {
        $rows = $groups->get($investor->id, collect());
        $prefix = $investor->isJuristic() ? 'rep_' : '';           // decision
        $reports[] = new InvestorSnapshot(
            name: InvestorHelper::fullName($investor),
            dividend_amount: (int) $rows->sum('distribution_amount'), // calculation
            post: $investor->getAttribute($prefix . 'post'),
        );
    }
});

// ✅ Correct: load returns data, process builds the result, save writes it
final class CreateClosing // connector (the control side)
{
    public function create(int $year, CarbonImmutable $now): Closing
    {
        return DB::transaction(function () use ($year, $now): Closing {
            $issuer   = $this->settings->issuer();               // load
            $snapshot = new ClosingSnapshot($year, $issuer, $now);
            $investors = Investor::query()->issuedFor($year)->with('distributions'); // load: build the query with Builder methods
            foreach ($investors->lazy() as $investor) {           // the connector executes the query and iterates
                $snapshot->add($this->builder->build($investor));  // process: no queries inside
            }

            return $this->saver->save($snapshot);                // save
        });
    }
}

// The process class can be unit-tested without a DB
final class InvestorSnapshotBuilder
{
    public function build(Investor $investor): InvestorSnapshot
    {
        // Uses only $investor and $investor->distributions
    }
}

// Unit test: set the data the process reads, then call it (no DB access)
$investor = new Investor(['juristic_type' => 'juristic', 'rep_post' => '100-0001']);
$investor->setRelation('distributions', new Collection([
    new Distribution(['distribution_amount' => 1000, 'tax_amount' => 204]),
]));

$snapshot = (new InvestorSnapshotBuilder())->build($investor);
```

## Service Classes

- **[Required]** Define methods for several operations in one service class only when every method uses exactly the same properties and only the behavior differs. If a property is used by only some of the methods, split the class. Do not get around this rule by receiving dependencies as method arguments.

  Why: when what only some operations use is mixed in, it is no longer visible which operation depends on what. Tests also have to prepare things that the operation under test does not use.

- **[Required]** Make the class name tell all the operations that the class has (for example, `CreateClosing`, `FinalizeClosing`; `ClosingPublication` if it has both publish and unpublish). If no name can cover all of them, split the class.
- **[Required]** In a service class, do not get objects with `app()` (the same applies to `resolve()`, `App::make()`, etc.). Receive the objects you need from outside (through the constructor, etc.) and hold them as properties.

  Why: when the behavior is switched by the class it delegates to, switch it by the object set to the property. If the class gets the object with `app()` inside itself, the switch happens through the container's bindings, and the place that builds the service class cannot see which class it delegates to. Switching it in tests also requires changing the container's bindings.

- **[Required]** Place service classes in the namespace of the feature (`App\Services\<Feature>\`). Do not place them by who uses the screen (`App\Services\Admin\`, etc.). A namespace named after a kind of user is for the services that operate on that user itself (for example, managing administrator accounts).

## Transactions

Use a transaction to keep the data consistent: a set of writes that must all be applied, or none of them.

- **[Mandatory]** Make a transaction for data consistency cover the set of writes that must succeed or fail together (for example, inserting a record and saving its ID on the row that refers to it). Encapsulate it in the service that performs those writes: the service opens it with `DB::transaction()` itself, whether it is called from a controller, a command, or a job, or from inside another service. Do not rely on the caller to open it.
  - Inside another transaction, Laravel runs `DB::transaction()` as a savepoint. An exception other than a concurrency error rolls back to the savepoint and is thrown again. Because exceptions are not caught inside a transaction (see the rule below), it reaches the outermost `DB::transaction()`, which rolls back everything. On a concurrency error such as a deadlock or a lock wait timeout, Laravel also throws the exception up to the outermost transaction, which rolls back everything; only the outermost transaction retries. A service's own writes are therefore applied all together or not at all, whether it is the outermost transaction or not. A caller that is not inside a transaction may catch the exception and continue; then only the writes of the service it called are rolled back.
  - When a service calls another service, each service opens the transaction that its own writes need. The connector's transaction ("Load, Process, Save" above) is the one for the writes it connects; it does not replace the transactions of the services it calls.
- **[Required]** Open a transaction with `DB::transaction()`. Do not write `DB::beginTransaction()`, `DB::commit()`, and `DB::rollBack()` by hand: the start and the end of the transaction end up apart, and rolling back needs a `catch`.
- **[Required]** Do not catch exceptions (do not write `catch`) in the callback passed to `DB::transaction()` or in the methods it calls as its work: do not swallow them, rethrow them, or wrap them in another exception and throw it. When an exception needs handling, catch it outside the transaction.
  - `try … finally` without `catch`, for cleanup, is fine.
  - So that the failed item can be identified, the code that throws gives the exception the information needed (IDs, etc.).
  - To let some items fail and continue with the rest, catch the exception outside each item's transaction. An expected failure such as a unique constraint violation is also caught outside the transaction, and the outcome is returned as a value (a check before writing alone cannot prevent the violation under concurrent requests). Use `upsert()` only when updating the existing row is allowed.
  - Another service that it calls may catch an expected exception outside its own transaction and return a fallback value; that is not covered by this rule. However, when that work must succeed together with the caller's own writes, the caller treats the fallback value as a failure and throws an exception (throwing is not catching, so it is fine). Concurrency errors such as deadlocks and lock wait timeouts are not expected exceptions, so no fallback value is returned for them.
- **[Required]** Open a transaction whose purpose is not data consistency in the caller that has that purpose, not in the service it calls. The caller may be a controller or another service. For example, whether several independent records are rolled back together when one of them fails, so that the result is easier to understand on screen, is decided by the caller that processes them together (a controller, or a service that handles them together), and that caller opens the transaction. Do not put it in the service that processes one record. Write the reason in a comment where the caller opens it.
- The number of attempts on a concurrency error such as a deadlock (`DB::transaction($callback, $attempts)`) is used only when that transaction is the outermost one. Inside another transaction, Laravel does not retry but throws the exception to the outer one, and only the outermost transaction retries. To retry, give the number of attempts to the outermost transaction.
- Whether to use a DB transaction to keep processing outside the database (sending mail, calling an external API, etc.) consistent with the data depends on the case. Design it carefully. For example, mail that was sent cannot be taken back when the transaction is rolled back afterwards; waiting for an external service inside a transaction keeps its locks held; and whether a job queued inside a transaction is rolled back with it depends on the queue driver.

## Concurrency Control (Locks)

The general principles are in [Concurrency Control](../CONCURRENCY.md). In Laravel, apply them as follows.

| Case | What to use |
| --- | --- |
| Stop a save when someone else changed the same data after the screen was opened | `HasRowFingerprint` (row fingerprint) from `lepusinc/laravel-foundation`: give it to the screen, and compare it when saving, inside a row lock |
| Read an existing row, decide on its content, then write | A row lock: `LockForUpdate` from `lepusinc/laravel-foundation` |
| One update statement is enough (decrease a remaining count, move a state, etc.) | A conditional `update()` (`->where(...)->update(...)`). For a state column, do it inside the model's dedicated method |
| No row exists yet (e.g., "create"), and duplicates must not be made | A unique constraint added in a migration (`unique()`), with `Cache::lock()` on top of it when needed |
| Run a whole unit of work spanning several rows or tables one at a time | `Cache::lock()` |
| Keep a scheduled command from running at the same time | The scheduler's `withoutOverlapping()` (and `onOneServer()` with several servers) |
| Keep queued jobs from running at the same time | The `WithoutOverlapping` job middleware, with a lock lifetime (`expireAfter()`) longer than the job takes |
| Keep the same job from being queued again while one is waiting or running | `ShouldBeUnique`. It does not keep two runs from overlapping: when a job runs past `retry_after`, another worker takes it again |

- **[Required]** Put locks and transactions (the control) in the coordinator, and separate them from the decisions and saving done inside (the content) as different methods (see "2. Separate Control Mechanisms from the Work They Run" in [Domain Logic](../DOMAIN_LOGIC.md)). This separation of roles matters more than whether a lock exists.
- **[Recommended]** Separate the lock from the work done while holding it not only into different methods but into different classes: the class that takes the lock only takes it and calls the work, and the work is a class of its own that does not know how the lock was taken.
- **[Required]** When taking a row lock, use `Lepus\Laravel\Foundation\Database\LockForUpdate` from `lepusinc/laravel-foundation`. Do not write `lockForUpdate()` directly in services. The class makes the start of the transaction and the lock appear at the same place, and throws when called outside a transaction. How to use it is in the [package's documentation](https://github.com/lepusinc/laravel-foundation/blob/main/docs/locks.md). (Projects that do not use this package are out of scope.)
- **[Required]** Use `Cache::lock()` as follows.
  - Use a store shared by all application servers (the `file` store is per server).
  - Make the lifetime comfortably longer than the time the process takes.
  - Acquire the lock outside the transaction and release it after the commit. Call the code that takes the lock from a place that is not inside any transaction (the outermost part of the coordinator). When it is called from inside an outer transaction, the inner `DB::transaction()` does not commit, and the lock is released before the outer commit. When an outer transaction is needed, the caller that owns that outer transaction takes the lock.
- **[Required]** Use the `WithoutOverlapping` job middleware as follows.
  - Use a lock store shared by all workers (the same as `Cache::lock()`).
  - Make the key identify the target (`new WithoutOverlapping($accountId)`). When jobs of different classes work on the same target, give them the same key and `shared()`: by default, the lock is separate for each class.
  - Set the lock lifetime (`expireAfter()`) longer than the job takes.
  - A job that cannot take the lock is released back to the queue, and that counts as an attempt. Decide `tries` or `retryUntil()` (and the delay, `releaseAfter()`) so that a waiting job does not fail before it runs. When skipping the job is fine, use `dontRelease()`.
- **[Required]** Do not write database named locks (such as MySQL `GET_LOCK`) directly in SQL.

```php
// ✅ Good: for "create" (no row yet), a unique constraint is the last line of defense, and Cache::lock() guards the whole process
// Call this method from a place that is not inside any transaction (inside an outer transaction, the lock would be released before the commit)
$result = Cache::store('database')->lock('closing:create', 600)
    ->get(fn () => DB::transaction(fn () => $this->createClosing($year))); // released after the commit; year has a unique constraint

return $result === false ? CreateResult::inProgress() : $result; // when the lock cannot be taken, stop without waiting
```

## Logging

Treat logs in two kinds: business occurrences (an operation was rejected, a record was finalized, etc.) and diagnostic logs (details of an external API failure, retries, batch progress, etc.). Log exceptions in the `Handler`, following [Exception Handling / Logging](./EXCEPTION_HANDLING.md).

- **[Mandatory]** Do not write logs in "process" classes (keep them free of side effects).
- **[Required]** For business occurrences, have the connector dispatch them with `event()`, and record them in an event listener.
- **[Conditional]** When the record and the operation do not need to succeed or fail together, decide when a listener runs on the event or the listener, not by where `event()` is called. A record that a listener saves inside the transaction, through the same database connection as the data, is committed or rolled back with the operation, so it needs no special timing.
  - Make a listener with side effects outside the database (mail, an external API, a file log, etc.) run after the commit, so that it does not run when the transaction is rolled back. A synchronous listener implements `ShouldHandleEventsAfterCommit`. A queued listener (`ShouldQueue`) implements `ShouldQueueAfterCommit`, because `ShouldHandleEventsAfterCommit` does not delay putting a queued listener on the queue. When every listener of the event must wait for the commit, make the event implement `ShouldDispatchAfterCommit`. These three need Laravel 10.30 or later. From Laravel 8.19 to before 10.30, give the listener `public $afterCommit = true;` instead (it works for both synchronous and queued listeners).
  - Before Laravel 11.0, the `sync` queue runs a queued listener at once and ignores `ShouldQueueAfterCommit` and `$afterCommit`. On Laravel 10.30 or later, when every listener of the event must wait for the commit, make the event implement `ShouldDispatchAfterCommit` instead, which delays the dispatch itself until the commit. When only some of the listeners must wait, or before Laravel 10.30, use a queue driver other than `sync`, or upgrade Laravel. These mechanisms wait for the last open transaction that Laravel tracks, not for the commit of the connection the operation used. When transactions on several database connections are open at once, design separately how the side effect follows the result of the operation's connection.
  - Have the connector dispatch the record of a rejected or failed operation after the outermost transaction ends, whether it commits or rolls back. A record written inside a transaction is rolled back with that transaction and with every transaction that encloses it.
- **[Required]** When the record and the operation must succeed or fail together (consistency of a process, in "2. Separate Control Mechanisms from the Work They Run" of [Domain Logic](../DOMAIN_LOGIC.md)), perform the data operation (row locks, state changes, saving) and then dispatch the event, within a single transaction.
  - Keep the data operation and the event dispatch separate in the code. Put the data operation in a service method or the like, and do not dispatch events inside it.
  - You do not have to nest transactions just to separate the data operation from the event dispatch. Do not remove the transaction that a called service opens for its own writes ("Transactions" above); in that case, the transactions may be nested.
  - Do not make the event or the listener run, or be queued, after the commit (`ShouldDispatchAfterCommit`, `ShouldHandleEventsAfterCommit`, the queue's `after_commit`, etc.). That happens after the outermost commit, so the record or the job ends up outside this transaction.
  - Take locks that are taken outside transactions, such as `Cache::lock()`, outside this transaction.
  - Write the record synchronously only when it is written through the same database connection as the data, so that it is committed in the same transaction. Write the listener following "Event Listener Exception Handling" in [Exception Handling / Logging](./EXCEPTION_HANDLING.md).
  - When the record is written later through a queue (including when it is written somewhere other than the database), put the job, inside this transaction, in a queue of the `database` driver that uses the same database connection as the operation (the queue's `connection` in `config/queue.php`). The other requirements follow consistency of a process in [Domain Logic](../DOMAIN_LOGIC.md).
- **[Required]** Write records with the shared listener and the shared mechanism. Do not create a dedicated handler or a way of recording for each feature. When something is missing (writing several records for one occurrence, etc.), add it to the shared mechanism.
- **[Mandatory]** Write diagnostic logs in the connector. Do not invent a way of logging for each class.
  - Receive the logger as the PSR-3 `Psr\Log\LoggerInterface` (through the constructor, or set it with `LoggerAwareInterface` and `LoggerAwareTrait`). If the project has a shared interface or trait for logging, use it.
  - Do not create, per class, your own logging methods or properties (such as a channel name or a message prefix), or classes that wrap the logger. Holding the received logger in a property is fine. Do not call the `Log::` facade or `logger()` directly.

```php
// ❌ Wrong: the service writes a business occurrence directly to the log
Log::info('The operation was rejected.', ['year' => $year, 'reason' => $reason]);
return new Rejection($reason);

// ✅ Correct: the connector dispatches an event, and a listener records it (a record of a rejection, dispatched after the outermost transaction ends)
event(new OperationRejected($year, $reason));
return new Rejection($reason);

// ✅ Correct: the record and the operation succeed or fail together. The event is dispatched after the data operation, within a single transaction
public function finalize(Closing $closing, User $actor): Closing
{
    return DB::transaction($this->lockForUpdate->withModel(
        $closing,
        function (Closing $locked) use ($actor): Closing {
            $finalized = $this->finalization->finalize($locked); // the data operation (dispatches no event)
            event(new ClosingFinalized($actor, $finalized));     // after the data operation, inside the same transaction

            return $finalized;
        },
    ));
}

// ❌ Wrong: each class invents its own way of logging and calls the facade directly
final class ImportMembers
{
    private function writeLog(string $message): void
    {
        Log::channel('batch')->info('[ImportMembers] ' . $message);
    }
}

// ✅ Correct: receive the shared interface and write through it
final class ImportMembers
{
    public function __construct(private readonly LoggerInterface $logger)
    {
    }

    private function skipRow(int $line, string $reason): void
    {
        $this->logger->warning('Skipped a row.', ['line' => $line, 'reason' => $reason]);
    }
}
```

Why:

- A business occurrence can be used not only for logs but also for action logs and notifications. As an event, it can gain new uses without changing the service.
- Even when the record and the operation must succeed or fail together, the record is written in a listener. Keeping the data operation and the event dispatch separate in the code shows where the data operation ends and where the consistency with the record begins.
- When each class logs in its own way, log formats diverge, and changing the destination or substituting the logger in tests has to be done class by class. Receiving the shared interface means a test only needs to pass a dummy logger.
