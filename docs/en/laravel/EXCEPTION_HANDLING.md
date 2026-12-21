# Exception Handling / Logging

This document defines guidelines for exception handling and logging in Laravel applications.

## Basic Policy

- **[Mandatory]** Centralize exception responses, command output, and logging in `app/Exceptions/Handler.php` (HTTP via `render()`, console via `renderForConsole()`, logging via `report()`). Do not catch exceptions within application code for the purpose of handling responses or logging.
- **[Mandatory]** Never catch `Throwable` in application-layer code. `Throwable` includes `Error` classes (`TypeError`, `ParseError`, `OutOfMemoryError`, etc.) that represent unrecoverable programming or runtime failures; these must propagate to the global exception handler (`App\Exceptions\Handler`) for centralized logging and response control. Application-layer `try`/`catch` must target `Exception` or a more specific subclass only. (Receiving `Throwable` as a parameter — e.g., the `failed(Event $event, Throwable $exception)` signature defined by Laravel — is not catching and is fine.)
- The following uses of exception catching are permitted:
  - Rolling back transactions (only in existing code that writes `DB::beginTransaction()` by hand; new code uses `DB::transaction()`, see "Transactions" in [Service](./SERVICE.md))
  - Closing files or resources
  - Returning `false` or a fallback value for expected exceptions (business logic branching), outside the callback of `DB::transaction()` (see "3. Exceptions" in [Transactions](../TRANSACTION.md))
  - Re-throwing with a user-facing message (see "Controller Exception Handling Patterns" below)
- **[Mandatory]** It is absolutely not permitted to catch and swallow exceptions solely for the purpose of changing UX. When the response must change depending on the outcome, express the outcome as a return value (see "Pattern 2" below).
- **[Mandatory]** Keep the Handler limited to generic exceptions: framework and HTTP exceptions (404, 419, 401/403, 422, etc.) and exception types shared across the whole application (such as the user-facing exception in "Pattern 1" below). Do not add branches for a feature's own exceptions to the Handler (`renderable()`, `$dontReport`, `instanceof` checks in `render()`, etc.).

  Why: the Handler is shared by every route. A branch for one feature puts that feature's knowledge in a global place, out of sight of the reader of the controller, and the response changes without any sign in the controller.

- **[Mandatory]** Handle a feature's outcomes as follows.
  - Expected outcomes that the screen must show (a conflict, a precondition not met, etc.): the service returns the outcome as a value, and the controller branches on it ("Pattern 2" below). Do not throw an exception for the Handler to convert.
  - Unexpected exceptions: leave them to the default handling (a 500 response and an `ERROR` log). Do not change their status code or log level.
- **[Required]** When an expected exception thrown by a service changes the controller's response, separate the class that throws the exception from the class that catches it and turns it into a value.
  - The class of the main work reports an expected failure with an exception and does not catch it itself. On success, it returns what it made (a model, etc.) as is, and does not wrap it in a type that represents the outcome (`Result`, `Success`, etc.). Only the higher-level class wraps it.
  - The higher-level class catches the exception, turns it into a value, and returns it. This falls under "Returning `false` or a fallback value for expected exceptions" above. Because it does not decide the response, it is neither catching an exception to control the response nor swallowing it.
  - The controller branches on the value that the higher-level class returns (see "Pattern 2" below).

  Exceptions that are not caught anywhere and are left to the default handling (the Handler's 500 response) are not covered by this rule. Neither is a service that returns the outcome as a value from the start.

- **[Recommended]** If a feature seems to need its own exception response, revisit the responsibility boundaries and exception design. The outcome is usually an expected one that should be a return value.

## Exception Class Design

- **[Mandatory]** There is currently no mechanism for changing the log level depending on the exception. Keep exceptions that the Handler logs at the default `ERROR` (Laravel does not log framework exceptions such as 404 or 422 by default).
- **[Mandatory]** If the log level ever needs to depend on the exception, design it as a mechanism before introducing it. Do not add individual exceptions ad hoc to the Handler (`$levels`, etc.).

  Why: when individual exceptions are written in the Handler, which exception is logged at which level is invisible from the feature's code. A failure that should be noticed can also be buried in a lower-level log.

- **[Recommended]** Create custom exception classes for domain-specific errors and express their meaning through the class name (e.g., `PaymentFailedException`, `ResourceNotFoundException`). This does not apply to Eloquent models: a model does not throw custom exceptions (see [Domain Model (Entities)](../DOMAIN_MODEL.md)).

## Log Level Guidelines

Use these levels when writing logs explicitly (business occurrences recorded in an event listener, and diagnostic logs written in the connector; see [Service](./SERVICE.md), "Logging").

| Level | Intended Use |
| --- | --- |
| `INFO` | Expected errors caused by the user, such as validation errors |
| `WARNING` | Business rule violations, retryable external service errors, etc. |
| `ERROR` | System failures, data inconsistencies requiring immediate attention |
| `CRITICAL` | Failures that render the service inoperable |

## Response

- **[Mandatory]** Centralize the conversion of exceptions to HTTP responses in `Handler`'s `render()` or `renderable()`, for generic exceptions only (see "Basic Policy"). The controller builds the response for a feature's own outcomes from the service's return value ("Pattern 2" below).
- **[Mandatory]** Do not include stack traces or internal information in production responses.
- **[Required]** Unify the error response format (structure and field names) across the entire application.

## Controller Exception Handling Patterns

Only the following two patterns are permitted when handling exceptions in controllers.

### Pattern 1: Re-throw with a user-facing message

Replace the low-level exception message with a user-safe message and re-throw as a user-facing exception. Use one user-facing exception class shared across the application; do not create one for each feature. The Handler identifies this exception type and renders a user-facing error response containing the message (the specific HTTP status code and view are Handler-side concerns). Always pass the original exception as `previous` to preserve the stack trace.

```php
// ✅ Permitted: replace with user-facing message and re-throw
try {
    // ...
} catch (Exception $e) {
    throw new XxxException(__('messages.alerts.try_again_later'), previous: $e);
}

// ❌ Prohibited: controller catches exception and controls redirect
try {
    // ...
} catch (Exception $e) {
    return redirect()->back()->with(['warning' => __('messages.alerts.try_again_later')]);
}
```

### Pattern 2: Service expresses outcome via return value, controller branches

When the response must change depending on the outcome (a redirect to a different page, an error message on the same page, a JSON error body, etc.), express the outcome as a return value rather than an exception, and have the controller branch on that value. The specific shape of the return value (a Result object, DTO, tuple, enum, `null` vs object, etc.) is an implementation detail — the point is that the outcome is carried as a value rather than thrown. When an exception is thrown inside the service, the higher-level class also turns it into a value before returning to the controller (see "Basic Policy").

```php
// ✅ Permitted: service returns the outcome and its reason as values; controller branches
$result = $updateService->save($fund, $values);
if ($result->failed()) {
    return redirect()->route('admin.fund.other', $fund->id)
        ->with(['warning' => $this->updateFailureFormatter->format($result->reason())]);
}

// ✅ Allowed: the higher-level class turns the exception thrown by the main work into a value, and the controller branches
// The main work: returns what it made as is, and reports an expected failure with an exception
public function execute(Input $input): Item
{
    if (!$input->isAcceptable()) {
        throw new ExpectedException(Reason::NotAcceptable);
    }

    return $this->createItem($input);
}

// The higher-level class: the only place that wraps it in a type that represents the outcome
public function execute(Input $input): Result
{
    try {
        $item = $this->mainService->execute($input);
    } catch (ExpectedException $e) {
        return Result::failure($e->reason());
    }

    return Result::success($item);
}

// The controller
$result = $this->upperService->execute($input);
if ($result->failed()) {
    // change the response based on $result->reason()
}

// ❌ Prohibited: controller catches exception and controls redirect target
try {
    $updateService->save($fund, $values);
} catch (Exception $e) {
    return redirect()->route('admin.fund.other', $fund->id)
        ->with(['warning' => __('messages.alerts.try_again_later')]);
}
```

## Event Listener Exception Handling

Laravel's official documentation explicitly prescribes only one pattern (`failed()` for `ShouldQueue` listeners); the rest is a design principle this project adopts: the caller of `event()` should not be aware of whether a listener is synchronous or queued. That is the listener's implementation detail and may change over time (e.g., adding `ShouldQueue` to an existing listener). Listener error handling therefore belongs on the listener side.

- **[Mandatory]** For queued listeners (`ShouldQueue`), let exceptions propagate out of `handle()`. Handle post-retry cleanup via the `InteractsWithQueue` trait and a `failed(Event $event, Throwable $exception)` method.

  Why: Laravel's queue retry mechanism (`$tries`, `backoff`, `retryUntil`) and the `failed()` callback only run if the exception propagates out of `handle()`. Wrapping `handle()` in try/catch disables both. See [Laravel Events — Handling Failed Jobs](https://laravel.com/docs/12.x/events#handling-failed-jobs).

- **[Recommended]** Do not wrap `event()` in try/catch at the dispatch site. Handle failures on the listener side.

  Why: exceptions propagate back to the dispatch site only for synchronous listeners, so the try/catch runs only while every listener is synchronous. The moment any listener adds `implements ShouldQueue`, the catch silently stops being invoked. This means the try/catch implicitly depends on the listener's execution mode (sync vs queued), which is an implementation detail. Laravel's official docs do not prescribe this — it is a design principle of this project.

- **[Required]** A listener that writes a record that must succeed or fail together with the operation (an operation log, an audit log, etc.; see "Logging" in [Service](./SERVICE.md)) works the same way, written as it is, whether it runs synchronously or through a queue. Switching between the two only takes adding or removing `ShouldQueue`.
  - Do not catch in `handle()`. When synchronous, the exception rolls back the operation's whole transaction; when queued, it is retried as in the [Mandatory] rule above.
  - Writing the same record several times results in one record (queue retries repeat it).
  - Use `InteractsWithQueue`, and notify someone in `failed()` that the record could not be written (it is called when the queue runs out of retries. It is not called for a job that fails because the event cannot be restored, such as when a model in the event was deleted. See Laravel's [Ignoring Missing Models](https://laravel.com/docs/12.x/queues#ignoring-missing-models) and [Failed Job Events](https://laravel.com/docs/12.x/queues#failed-job-events)).
  - Which way it runs follows "Logging" in [Service](./SERVICE.md), and the other requirements for a queue follow consistency of a process in [Domain Logic](../DOMAIN_LOGIC.md).
  - Before switching to a queue, prepare what running on a queue needs (such as notification of failed jobs) as general rules and mechanisms. Keep the listener written so that it does not change at that point.

  Why: catching in a synchronous listener commits the operation without its record, and catching in a queued listener stops the retries and loses the record. When the same code works correctly both ways, switching between synchronous and queued to suit the record's destination or load does not require rewriting the listener. Whether they must succeed or fail together is a matter of the feature's specification, not the listener's implementation detail, so the recording stays in the listener rather than in the caller.

- **[Recommended]** For other synchronous listeners, if the listener is a side-effect whose failure must not break the main flow (e.g., updating a view count), catch inside `handle()` and `report()` the exception. If the main flow uses the listener's result (data it creates, or a value it decides), move the logic into the caller or a dedicated service.

  Why: Laravel does not prescribe a pattern for synchronous listener exceptions — it is a design judgment. Listeners are intended for loosely coupled side-effects; logic whose result the main flow uses does not belong in a listener.

```php
// ✅ Correct: a listener for a record that must succeed or fail together with the operation — works as it is, synchronous or queued
class RecordOperationLogListener // to run it through a queue, only add implements ShouldQueue
{
    use InteractsWithQueue;

    public function handle(OperationEvent $event): void
    {
        // No catch: when synchronous, it rolls back the operation's whole transaction; when queued, it is retried
        $this->operationLog->record($event); // writing the same occurrence several times results in one record
    }

    public function failed(OperationEvent $event, Throwable $exception): void
    {
        // When the queue runs out of retries, log that the record could not be written; the project's error-log monitoring notifies someone.
        // Wrap it in the shared exception: the Handler does not log some exceptions (such as ModelNotFoundException)
        report(new OperationLogFailedException($event, previous: $exception));
    }
}

// ✅ Correct: synchronous side-effect listener — catch inside handle() to protect the main flow
class IncrementViewCountListener
{
    public function handle(DocumentViewed $event): void
    {
        try {
            $this->viewCounter->increment(...);
        } catch (Exception $e) {
            report($e);
        }
    }
}

// ✅ Correct: queued listener — let exceptions propagate; clean up in failed()
class SendNotificationListener implements ShouldQueue
{
    use InteractsWithQueue;

    public function handle(FundUpdated $event): void
    {
        // No try/catch — let exceptions propagate so the queue can retry.
        $this->notifier->send(...);
    }

    public function failed(FundUpdated $event, Throwable $exception): void
    {
        report($exception);
    }
}

// ❌ Prohibited: queued listener wraps handle() in try/catch
class SendNotificationListener implements ShouldQueue
{
    public function handle(FundUpdated $event): void
    {
        try {
            $this->notifier->send(...);
        } catch (Throwable $e) {
            report($e); // Queue cannot retry; failed() is never called.
        }
    }
}

// ❌ Discouraged: caller wraps event() in try/catch
// Works only while the listener is synchronous. If the listener later adds
// `implements ShouldQueue`, this catch silently stops running — the caller
// becomes coupled to an implementation detail of the listener.
try {
    event(new UpdateFundEvent(...));
} catch (Throwable $e) {
    report($e);
}
```
