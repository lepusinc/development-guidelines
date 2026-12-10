# Domain Model (Entities)

This document defines framework-independent guidelines for designing entities (domain objects that hold state). Rules specific to Laravel's Eloquent models are in [Eloquent Model](./laravel/ELOQUENT.md).

## 1. State & Lifecycle

State transitions are the application's control flow itself. If state can be overwritten from anywhere, impossible states and inconsistent accompanying values appear. Therefore, the entity itself protects its state.

- **[Mandatory]** An entity's state (status, result, active/inactive flags, and other values that drive application control) must be changeable only through the entity's dedicated methods. Do not set state values directly from outside the entity, such as from services, controllers, or UI handling.
- **[Mandatory]** Values that accompany a state change (requested-at, finalized-at, reason, etc.) must be accepted only as arguments of the dedicated method that changes the state. Do not allow accompanying values to be set through separate setters or mass assignment.
- **[Mandatory]** Check whether the state change is allowed (whether the transition from the current state is valid and its preconditions are met) inside the dedicated method. Throw an exception when the change is not allowed.
- **[Required]** For each operation that is allowed only in some states, give the entity a method that only returns whether the operation is allowed, as a boolean (for example, `canFinalize()`). The dedicated method checks with the same method.
- **[Required]** The exception that the dedicated method throws is a safety net against calling it by mistake. Throw a generic logic error (in PHP, `LogicException`). Do not make the entity throw the reason for rejecting the operation: do not create exception classes that carry the reason, or methods such as `ensure…()` that throw it.
- **[Required]** The caller (a service) decides whether to reject the operation and with which reason. It checks with the boolean method first (when it takes a lock, after taking the lock), and when the operation is not allowed, it returns the reason as a value. Do not catch the entity's exception to branch on it. When the exception is thrown, the code has a bug, so leave it to the default error handling.
- **[Required]** Dedicated methods that change the state, and methods that only set or process the entity's own data, return the entity itself (in PHP, the return type `static` and `return $this;`), so that the caller can chain calls. Such methods seldom have anything else to return.
- **[Required]** When a state change requires the state of child entities to be kept in sync, sync them inside the parent's dedicated method. Do not allow the child's state alone to be changed from outside.
- **[Required]** Even when bulk updates are used for persistence reasons, encapsulate them inside dedicated methods. Do not bulk-update state columns directly from outside the entity.

```text
// Bad: state and accompanying values are set directly from outside
batch.status = IN_PROGRESS
batch.requestedAt = now()

// Good: the dedicated method checks the transition and records the accompanying value together
batch.markRequested(requestedAt = now())

// Bad: the entity throws the reason, and the caller catches the exception to branch on it
try:
    closing.finalize(now())
catch ClosingRejected as e:
    return Rejected(e.reason)

// Good: the caller checks first and decides the reason; the entity throws only when it is called by mistake
if not closing.canFinalize():
    return Rejected(closing.isFinalized() ? ALREADY_FINALIZED : NOT_DRAFT)
closing.finalize(now()).save()   // finalize() returns the entity itself
```
