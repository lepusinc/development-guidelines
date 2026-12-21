# Concurrency Control

This document defines framework-independent guidelines for protecting data from work that runs at the same time (concurrency control). How to apply them in Laravel is in [Service](./laravel/SERVICE.md), "Concurrency Control (Locks)".

## 1. Cases and Mechanisms

Choose the mechanism by what you need to protect.

| Case | Mechanism to use |
| --- | --- |
| Stop a save when someone else changed the same data after the screen was opened | Optimistic concurrency control: give the screen the version or fingerprint read with the data, and compare it when saving. Make the comparison and the write one step, with a row lock or a conditional update |
| Read an existing row, decide on its content, then write (e.g., check the state, then update or delete) | Pessimistic concurrency control: a row lock |
| One update statement is enough (decrease a remaining count, move a state, etc.) | A conditional update (an atomic update). No lock is needed |
| No row exists yet (e.g., "create"), and duplicates must not be made | A unique constraint |
| Run a whole unit of work spanning several rows or tables one at a time | An exclusive lock with a lifetime |
| Keep scheduled or asynchronous jobs from running at the same time | The duplicate prevention of the job mechanism |

## 2. Rules

- **[Required]** Whether a process must not let a race break data integrity is decided by the feature's specification.
- **[Required]** Make a database constraint (such as a unique constraint) or a database lock (a row lock, a conditional update) the last line of defense for data correctness. An exclusive lock with a lifetime is released when the lifetime expires and is not tied to the transaction, so only put it on top of them.
- **[Recommended]** A process that decides based on a row's content and then writes should lock that row and reload it inside a transaction before deciding. When deciding on a value read without a lock, another transaction can commit between the decision and the write.
- **[Required]** When locking several things, take the locks in the same order in every process (to prevent deadlocks).
- **[Required]** Decide what happens when a lock cannot be taken (how long to wait, or stop at once), and make the reason visible to the user.
- **[Recommended]** Hold a lock for a short time. Do not wait for a response from an external API, etc., while holding it.
- **[Mandatory]** The work done while holding a lock does not know that the data is locked. It does not take that into account, and does not assume it. For example, it does not:
  - check whether the data is locked (including checking it indirectly, e.g., by whether a relation was loaded)
  - branch on whether a lock is held
  - require, in its arguments or comments, that locked data is passed

  The side that takes the lock guarantees that the work uses the locked data, because whether data is locked is a matter of how it is called, not of the data's state. Decisions on the data's state (deleted, finalized, etc.) may be made in the work.
- Separating the lock from the work done while holding it, and using general-purpose mechanisms for the lock itself, are in [Domain Logic](./DOMAIN_LOGIC.md), "2. Separate Control Mechanisms from the Work They Run".
