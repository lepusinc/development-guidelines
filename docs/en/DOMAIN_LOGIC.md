# Domain Logic (Load, Process, Save)

This document defines framework-independent guidelines for structuring business logic. Separate I/O (loading and saving data) from the logic you write (processing data), so that the logic can be unit-tested without I/O. How to apply them in Laravel is in [Service](./laravel/SERVICE.md). Rules for testing are in [Unit Test Guidelines](./testing/UNIT_TEST.md).

## 1. Separate I/O from Logic

When I/O (DB reads and writes, settings, external APIs, files, sending mail, etc.) and logic (decisions, building, calculation) are mixed in one method, the logic cannot be tested without I/O. It also cannot be reused when only the data source differs (for example, a screen and a data migration that must produce the same result). Therefore, split business logic into the following three roles.

| Role | Responsibility | Must not do |
| --- | --- | --- |
| Load (input) | Fetch data from the DB, settings, or external services, and return it | Decide, build, or calculate |
| Process (logic) | Build the result from its arguments only | Read from or write to the DB, settings, or external services |
| Save (output) | Write the given result | Decide what to write |

- **[Mandatory]** Split business logic into three roles: load, process, and save. Do not mix them within a single method or closure.
- **[Mandatory]** "Process" builds its result from its arguments only. Do not read the DB, settings, or external APIs from inside it. The caller loads the required data first and passes it as arguments or properties.
- **[Mandatory]** "Process" performs no output I/O (it does not write to the DB, files, or external services). Express the result as a return value (a value object, a DTO, a list of changes, etc.) or by calling the dedicated methods of the entities it received as arguments. How to change an entity's state follows [Domain Model (Entities)](./DOMAIN_MODEL.md).
- **[Required]** Do not obtain the current time or random values inside "process". The caller passes them as arguments.
- **[Required]** "Load" only fetches data. Put the decisions, building, and calculation on the fetched data in "process". (Filtering and aggregation that can only be done efficiently in the DB may stay in "load".)
- **[Required]** "Save" only writes the result it is given. Put the decision about what to write in "process". Do not set an entity's state columns directly inside "save" (save the entity after its state was changed through its dedicated methods; see [Domain Model (Entities)](./DOMAIN_MODEL.md)).
- **[Required]** If the roles cannot be separated, revise the implementation, not the way the test is written.
- **[Required]** Business processes (reading, processing, saving) and entities neither choose display labels nor format values into display strings. Return results as values (enums, objects, dates, numbers, etc.), and turn them into strings in the display layer.
- **[Required]** Every output that shapes data for users or outside parties belongs to the display layer: not only screens but also files such as CSV, emails, and PDFs. Business processes do not know the shape of the output. How roles are split inside the display layer follows the framework-specific guidelines (for Laravel, [View](./laravel/VIEW.md)).
- **[Required]** Paginate where the request is received, such as in the controller. Do not paginate in business processes or repositories. How many items to show at a time is a matter of the shape of the output.

```text
// Bad: one method loads, decides, and saves
function createClosing(year):
    for row in db.query("... where year = ?", year):      // load
        if row.investor is null: continue                  // decide
        paidOn = row.paidAt ?? row.scheduledAt             // decide
        db.insert("closing_rows", {..., paidOn})           // save

// Good: each role is separate; the caller only connects them
function createClosing(year, now):
    rows    = loader.rowsFor(year)             // load: returns data only
    closing = builder.build(year, rows, now)   // process: arguments in, result out
    saver.save(closing)                        // save: writes what it is given
```

## 2. Separate Control Mechanisms from the Work They Run

Loops, asynchronous processing, transactions, locks, file operations, caches, and exception handling are mechanisms for running work. When logic is written directly inside a mechanism, the logic cannot be taken out and tested on its own. Therefore, separate the mechanism from the work it runs.

- **[Required]** Loops: move the work for one item into a separate method. The loop side only iterates over the targets and calls that method. This also applies when loading data in pieces (chunks, cursors): do not write the per-item work directly inside the loading loop.
- **[Recommended]** Write the condition that selects the loop's targets as a method that takes one item and only returns a boolean, and pass that method to the collection's filter. Do not write the "skip" decision inside the loop or inside the per-item work.
  - This form is for the case where whether each item is a target does not depend on the other items.
  - When the result of processing an earlier item changes whether a later item is eligible (a remaining balance that decreases, stopping when a limit is reached, etc.), do not select the targets with a filter before the loop. Write a method that takes the running state (such as the remaining balance) and one item and returns that item's result and the next state, and have the loop side only call it in order and pass the state along.
  - When the remaining items no longer need to be processed (a limit was reached, etc.), that method returns "stop here" together with the result. The loop side only stops when it sees it (it does not keep reading the rest). The decision whether to stop lives in that method.
- **[Required]** Make each method take the unit it processes as one argument: one item for per-item work, and the collection for the loop over it. Do not take things at different levels side by side (for example, a collection of parents and a collection of their children as separate arguments), because the reader cannot tell which unit the method works on. To pass the children with their parent, put them in the parent (for example, as its loaded relation).
- **[Required]** Asynchronous processing: separate receiving, retrying, and failure handling of queues and jobs from the actual work.
- **[Required]** Transactions: separate beginning, committing, and rolling back a transaction from the work done inside it. Where to open a transaction and the other rules are in [Transactions](./TRANSACTION.md).
- **[Required]** Locks: separate taking and releasing a lock from the work done while holding it.
- **[Required]** File operations: separate opening and closing files and cleaning up temporary files from the work that writes or reads their contents.
- **[Required]** Caches: separate reading and writing the cache and its expiry from the work that builds the value.
- **[Required]** Exception handling: when an exception needs to be caught, separate the part that catches it and decides whether to continue or stop from the work that may throw. Under which conditions the work throws is part of the work's specification. When catching is permitted, and where logging and responses belong, follow the framework-specific guidelines (for Laravel, [Exception Handling / Logging](./laravel/EXCEPTION_HANDLING.md)).
- **[Required]** Do not put logic on the control side.
- **[Required]** Do not pass a control mechanism (a lock, a transaction, etc.) a value that the caller uses only to build the result of a failure. The mechanism only reports that it failed (the lock could not be taken, etc.). The caller, which has that value, builds the result shown to the user.
- **[Required]** Consistency of a process: whether an operation and its record (an operation log, an audit log, etc.) must succeed or fail together is decided by the feature's specification. When they must, no record of success is left when the operation fails. Write the record in one of the following ways. How this is achieved depends on where the record is stored (a database, a file, an external service, etc.), but the requirement does not.
  - Write it together with the operation: when the record fails, the operation fails too, and nothing of the operation's result is left.
  - Write it later through a queue (asynchronously): meet all of the following.
    - The specification accepts that, between the commit of the operation and the writing of the record, there are operations without a record.
    - Store the job that writes the record in the same unit as the operation: when the operation is committed, the job always remains, and when the operation is rolled back, the job does not remain.
    - Writing the same record several times through retries results in one record.
    - When the record still cannot be written after the retries run out, notify someone, and decide in advance how to fix it.
    - When the order of records matters, order them by the time of the operation, etc., not by the order in which they were written.
- **[Required]** The control side makes an operation and its record succeed or fail together. The work does not contain the recording, and does not know that a record exists.
- **[Required]** The class of the work does not take as arguments an operator or a request that is needed only for a log (an operation log, an audit log, etc.). It takes the values needed for business decisions as arguments.
- **[Required]** For the mechanisms themselves, such as transactions, locks, file operations, caches, records (logs), and queues (such as notification of failed jobs) (how a lock is taken and released, how a record is written, etc.), use ones built for general use (the framework's features or shared packages). Do not write the mechanism itself for each feature. When a general-purpose one lacks what you need, add it to that general-purpose one. How a feature uses a mechanism (where to take a lock, what to do when it cannot be taken, etc.) may be written for each feature.
- **[Required]** When a general-purpose mechanism is used in a way that does not meet its preconditions (locking a row outside a transaction, saving a relation that has not been loaded, etc.), do not let it do nothing and finish normally. Throw the general exception that represents an error in the program's logic (in PHP, `LogicException`). If the misuse is silently ignored, nobody can notice that the lock or the save did not take effect.
- **[Required]** Make the work (including per-item work) callable from unit tests: do not make it `private`, or move it to a separate class.

```text
// Good: the loop, the target check, and the per-item work are separate methods
function build(year, rows, now):               // loop: selects the targets, iterates, and calls the per-item method
    closing = Closing(year, now)
    for row in rows.filter(isTarget):          // pass the check method itself to the filter
        closing.add(buildRow(row))
    return closing

function isTarget(row):                        // target check: takes one item and returns a boolean; unit-tested without a DB
    return row.investor is not null            // same condition as the bad example above

function buildRow(row):                        // per item: unit-tested without a DB
    paidOn = row.paidAt ?? row.scheduledAt
    return ClosingRow(row.id, paidOn, row.amount)
```

## 3. Testing

Aim tests at the logic you wrote.

- **[Required]** Cover the branches and boundary values of "process" (including per-item work) with unit tests that do not use I/O. The [Unit Test Guidelines](./testing/UNIT_TEST.md) only recommend minimizing dependencies on out-of-process resources; for tests of "process", not using I/O is required.
- **[Required]** In unit tests of "process", set all the data it reads on its arguments before calling it. Do not let the test fetch missing data from the DB.
- **[Required]** Do not create DB records to verify the branches of "process".
- **[Required]** When "load" or "save" has conditions you wrote yourself (search conditions, locks, bulk-update conditions, etc.), they are your own logic. Verify them with tests that use the real thing (a DB, etc.).
- **[Recommended]** Do not test parts that only call an already-tested library (ORM saves, HTTP clients, etc.). Such tests only duplicate the library's own tests. (For the framework's rollback, see "What Not to Test" in [Testing Guidelines](./testing/README.md).)
- **[Required]** Verify the control side (loops, asynchronous processing, transactions, exception handling) and the overall flow with feature tests or similar.
