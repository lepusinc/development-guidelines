# View (Display)

This document defines guidelines for turning values into what the user sees in Laravel applications: formatting values, building HTML, and display text.

## 1. Scope

- **[Required]** Apply these rules to newly written or changed code. Fix existing code that does not follow them in a separate PR, as a refactoring that does not change behavior.

## 2. Roles

When a value is turned into a display string in many places, the same value is shown differently from screen to screen (date formats, the mark for "no value", etc.). Therefore, split the roles as follows.

| Role | Responsibility | Must not do |
| --- | --- | --- |
| Formatter | Turn a value into a display string (dates, amounts, postal codes, addresses, the name of a status, etc.) | Build HTML, load data |
| Blade component / template | Build HTML (which value goes where, CSS classes, etc.) | Turn values into display strings itself |
| lang file | Hold display text and labels (field names, messages, etc.) | — |

- **[Required]** Turn values into display strings in formatters. Do not write the conversion (`$isRead ? 'Read' : 'Unread'`, `->format('Y/m/d')`, `number_format()`, etc.) in Blade components, templates, services, or models.
- **[Required]** Put general-purpose formatting (dates, amounts, postal codes, addresses, etc.) in shared formatters, not in a class of one feature. When a format is missing, add it to the shared formatter. Shared formatters take plain values (strings, numbers, dates), not a feature's models.
- **[Required]** Put conversions that only one feature uses (the display name of that feature's status, etc.) in a formatter of that feature.
- **[Required]** Blade components only build HTML, and call formatters for conversions. When several screens of a feature lay out the same values in the same way, make that layout a Blade component of the feature.

## 3. Display Text

- **[Required]** Do not put display text in models, in services that do business logic, or in helpers. Express outcomes and reasons as values (an enum and the data the text needs), and choose the text in the view layer (a formatter, a Blade component, a template) or in the controller. A service returns values (a date, an amount), not formatted strings.
- **[Required]** Put display text and labels (field names, etc.) in lang files, one place for each text. Forms, templates, and events read them from there. Do not write the same label in several places.

```php
// ❌ Wrong: the service returns a formatted string, and the component chooses the text
return $document->read_at->format('Y/m/d H:i');          // service
$this->label = $isRead ? 'Read' : 'Unread';              // Blade component

// ✅ Correct: the service returns the value, and formatters turn values into strings
return $document->read_at;                               // service: returns a date
$this->label = $this->readStateFormatter->format($isRead); // the formatter reads the text from the lang file
```
