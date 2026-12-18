# View (Display)

This document defines guidelines for turning values into what the user sees in Laravel applications: formatting values, building HTML and other outputs such as CSV, and display text.

## 1. Roles

When a value is turned into a display string in many places, the same value is shown differently from screen to screen (date formats, the mark for "no value", etc.). Therefore, split the roles as follows.

| Role | Responsibility | Must not do |
| --- | --- | --- |
| Value (enum, etc.) | Express what it is (a status, a reason, etc.) | Hold display labels, format |
| Formatter | Turn one value into a display string (choosing a label, the format of a date or an amount, hyphen-separated, joining an address, etc.) | Decide where it goes, build HTML or CSV rows, load data |
| View (Blade component / template, the definition of an output such as CSV) | Decide which value goes where and in what order, and which formatter is used for which value (building HTML, CSS classes, CSV columns, etc.) | Turn values into display strings itself |
| lang file | Hold display text and labels (field names, messages, etc.) | — |

- **[Required]** Turn values into display strings in formatters. Do not write the conversion (`$isRead ? 'Read' : 'Unread'`, `->format('Y/m/d')`, `number_format()`, etc.) in Blade components, templates, definitions of outputs such as CSV, services, models, or values (enums, etc.).
- **[Required]** Put general-purpose formatting (dates, amounts, postal codes, addresses, etc.) in shared formatters, not in a class of one feature. When a format is missing, add it to the shared formatter. Shared formatters take plain values (strings, numbers, dates), not a feature's models.
- **[Required]** Put conversions that only one feature uses (the display name of that feature's status, etc.) in a formatter of that feature.
- **[Required]** When the same value needs a different label or format depending on where it is shown (a different display name on the screen and in the CSV, etc.), split the formatter or choose by a formatter argument. Do not add methods that return a label per use to a value (an enum, etc.).
- **[Required]** Treat outputs such as CSV files and emails as views too. Separate the part that decides which value goes in which column or place (the definition of the output) from the formatters that turn values into strings. Do not build output rows or bodies in services that do business logic.
- **[Required]** Blade components only build HTML, and call formatters for conversions. When several screens of a feature lay out the same values in the same way, make that layout a Blade component of the feature.
- **[Required]** Make a custom Blade directive only turn its expression into PHP code that calls a formatter, and do not put formatting logic in it. If the formatting is inside the directive, outputs other than views, such as CSV, cannot use it.

## 2. Display Text

- **[Required]** Do not put display text in models, in values (enums, etc.), in services that do business logic, or in helpers. Express outcomes and reasons as values (an enum, an object, etc., including the data the text needs that the caller does not have), and choose the text in the view layer (a formatter, a Blade component, a template) or in the controller. A service returns values (a date, an amount), not formatted strings.
- **[Required]** Put display text and labels (field names, etc.) in lang files, one place for each text. Forms, templates, and events read them from there. Do not write the same label in several places.

```php
// ❌ Wrong: the service returns a formatted string, and the component chooses the text
return $document->read_at->format('Y/m/d H:i');          // service
$this->label = $isRead ? 'Read' : 'Unread';              // Blade component

// ✅ Correct: the service returns the value, and formatters turn values into strings
return $document->read_at;                               // service: returns a date
$this->label = $this->readStateFormatter->format($isRead); // the formatter reads the text from the lang file
```

## 3. Passing Values to Scripts

How to split frontend scripts into logic and the DOM, and what to pass from the server, is in [Frontend Script](../FRONTEND_SCRIPT.md). This section covers how to pass the values from Blade.

- **[Required]** Do not write logic (calculations, input checks, state decisions) in a script inside a Blade template or component (including `@push('scripts')` and `@section('script')` blocks). Put it in a JavaScript module built by the project's bundler (Vite or Laravel Mix), and load it with `@vite` or `mix()`. A short startup that only connects events to functions exported by a module may stay in Blade.
- **[Required]** Do not write Blade output inside JavaScript code (`const max = {{ $max }};`, `if ({{ $isAdmin ? 'true' : 'false' }})`, etc.). Pass the values as data attributes or JSON instead.
- **[Required]** Output data attributes with `{{ }}`, which escapes the value for HTML. Do not use `{!! !!}` for values passed to scripts.
- **[Required]** Output JSON with `@json` (or `Js::from`) inside a `<script type="application/json">` element. These escape `<`, `>`, `&`, and quotes, so a value that contains `</script>` cannot end the element. Do not build JSON by joining strings, and do not output `json_encode()` with `{!! !!}`.
- **[Required]** Prepare the values to pass (lists, totals the server calculated, limits, etc.) in the controller or a Blade component class, not in `@php` blocks in the template.

```blade
{{-- ❌ Wrong: server values written into the script, and the logic is in the template --}}
<script>
    const max = {{ $fund->max_units }};
    $('.priority-unit').on('input', function () { /* check and calculate here */ });
</script>

{{-- ✅ Correct: values as data attributes and JSON; the logic is in a module --}}
<input class="priority-unit" data-applied-units="{{ $investor->applied_units }}">
<script type="application/json" id="lottery-data">@json(['maxUnits' => $fund->max_units])</script>
@vite('resources/js/lottery-page.js')
```
