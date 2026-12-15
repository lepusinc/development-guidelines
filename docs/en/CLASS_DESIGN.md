# Class Design

This document defines framework-independent guidelines for designing classes in general. Rules specific to entities are in [Domain Model (Entities)](./DOMAIN_MODEL.md).

## 1. Return Values of Methods

- **[Required]** A method that only updates the object's own data and has nothing else to return returns the object itself (in PHP, the return type `static` and `return $this;`). This includes the dedicated methods that change an entity's state. An object that cannot be changed (a value object, etc.) does not change itself and returns a new object instead.

  Why: to make it a fluent interface, so that the caller can chain calls.

```php
// Bad: the method returns nothing, so the caller cannot chain calls
public function recalculate(): void
{
    $this->total = $this->items->sum('amount');
}

// Good: the method returns the object itself
public function recalculate(): static
{
    $this->total = $this->items->sum('amount');

    return $this;
}

$closing->recalculate()->save();
```

- **[Recommended]** Put in the result value that a method returns only what is known inside that method (the reason, the thing that blocks it, etc.). Do not put in the input the caller passed (the target year, an ID, etc.). The caller uses the values it already has.
