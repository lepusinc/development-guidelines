# Transactions

This document defines framework-independent guidelines for database transactions. How to apply them in Laravel is in [Service](./laravel/SERVICE.md), "Transactions".

## 1. Purpose and Where to Open a Transaction

Use a transaction to keep the data consistent: a set of writes that must all be applied, or none of them.

- **[Mandatory]** Make a transaction for data consistency cover the set of writes that must succeed or fail together (for example, inserting a record and saving its ID on the row that refers to it). Encapsulate it in the service that performs those writes: the service opens it itself, whether it is called from a controller, a command, or a job, or from inside another service. Do not rely on the caller to open it.
  - When a service calls another service, each service opens the transaction that its own writes need. The transaction of the side that connects the work (the control side; see [Domain Logic](./DOMAIN_LOGIC.md), "2. Separate Control Mechanisms from the Work They Run") is the one for the writes it connects; it does not replace the transactions of the services it calls.
- **[Required]** Use a transaction mechanism that can nest transactions (for example, one that runs an inner transaction as a savepoint), so that a called service can open its own transaction inside the caller's (the rule above). As a rule, do not use a framework or library whose transactions cannot nest.
- **[Required]** Open a transaction whose purpose is not data consistency in the caller that has that purpose, not in the service it calls. The caller may be a controller or another service. For example, whether several independent records are rolled back together when one of them fails, so that the result is easier to understand on screen, is decided by the caller that processes them together (a controller, or a service that handles them together), and that caller opens the transaction. Do not put it in the service that processes one record. Write the reason in a comment where the caller opens it.
- **[Required]** Open a transaction with a mechanism that keeps its start and its end in one place (for example, one that runs a callback, commits when the callback returns, and rolls back when it throws). Do not write the start, the commit, and the rollback by hand: the start and the end of the transaction end up apart, and rolling back needs a `catch`.

## 2. The Work Done inside a Transaction

- **[Mandatory]** The work done inside a transaction does not know that it runs inside a transaction. It does not take that into account, and does not assume it. For example, it does not:
  - check whether it is inside a transaction
  - branch on whether a transaction is open
  - wait for the commit to do something (what happens after the commit is done by the side that opens the transaction)
  - require, in its arguments or comments, that it is called inside a transaction
- A control mechanism that presupposes a transaction (a row lock, etc.) checking that precondition is not covered by this rule: it is the control side, not the work done inside the transaction. How a general-purpose mechanism handles a use that does not meet its preconditions is in [Domain Logic](./DOMAIN_LOGIC.md), "2. Separate Control Mechanisms from the Work They Run".
- Separating beginning, committing, and rolling back a transaction from the work done inside it is in [Domain Logic](./DOMAIN_LOGIC.md), "2. Separate Control Mechanisms from the Work They Run".

## 3. Exceptions

- **[Required]** Do not catch exceptions (do not write `catch`) inside a transaction: neither in the code run as the transaction (for example, the callback passed to the mechanism that opens it) nor in the methods it calls as its work. Do not swallow them, rethrow them, or wrap them in another exception and throw it. When an exception needs handling, catch it outside the transaction.
  - `try … finally` without `catch`, for cleanup, is fine.
  - So that the failed item can be identified, the code that throws gives the exception the information needed (IDs, etc.).
  - To let some items fail and continue with the rest, catch the exception outside each item's transaction. An expected failure such as a unique constraint violation is also caught outside the transaction, and the outcome is returned as a value (a check before writing alone cannot prevent the violation under concurrent requests).
  - Another service that it calls may catch an expected exception outside its own transaction and return a fallback value; that is not covered by this rule. However, when that work must succeed together with the caller's own writes, the caller treats the fallback value as a failure and throws an exception (throwing is not catching, so it is fine). Concurrency errors such as deadlocks and lock wait timeouts are not expected exceptions, so no fallback value is returned for them.

## 4. Retries

- **[Required]** Retry on a concurrency error such as a deadlock only from the outermost transaction. A deadlock rolls back the whole transaction in many databases, so retrying only an inner part cannot redo the writes that were already rolled back.

## 5. Processing outside the Database

- Whether to use a DB transaction to keep processing outside the database (sending mail, calling an external API, etc.) consistent with the data depends on the case. Design it carefully. For example, mail that was sent cannot be taken back when the transaction is rolled back afterwards; waiting for an external service inside a transaction keeps its locks held; and whether a job queued inside a transaction is rolled back with it depends on the queue driver.
- Keeping an operation and its record (an operation log, an audit log, etc.) consistent is in [Domain Logic](./DOMAIN_LOGIC.md), "2. Separate Control Mechanisms from the Work They Run".
