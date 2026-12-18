# Frontend Script

This document defines framework-independent guidelines for JavaScript that runs in the browser on pages the server renders. It applies the idea of [Domain Logic](./DOMAIN_LOGIC.md) (separate I/O from logic) to the browser, so that the logic can be unit-tested without a browser or a server. How to pass values from Blade in Laravel is in [View](./laravel/VIEW.md). Rules for testing are in [Unit Test Guidelines](./testing/UNIT_TEST.md#frontend-script-tests) and [E2E Test Guidelines](./testing/E2E_TEST.md).

## 1. Separate the DOM from Logic

When calculations, input checks, and state decisions (whether a button can be pressed, etc.) are written in a script inside a template, mixed with reading and writing the DOM, the logic can only be checked by opening the page in a browser. Tests on the server cannot run it, and the same calculation cannot be reused on another screen. Therefore, split frontend scripts into the following roles.

| Role | Responsibility | Must not do |
| --- | --- | --- |
| Logic (module) | Build the result from its arguments only: calculations, input checks, state decisions. Return the result as values (numbers, booleans, error codes, etc.) | Read or write the DOM, read global variables, call the server, show dialogs |
| DOM (module) | Read values from the DOM and pass them to the logic. Reflect the logic's result in the DOM (enable or disable buttons, show totals and messages, show confirmation dialogs) | Calculate, check, or decide |
| Startup (entry point) | Find the elements, read the values the server passed, and connect events to the DOM functions | Hold logic |
| Template | Build the HTML, and pass the values the script needs as data attributes or JSON (see "2. Passing Values from the Server") | Hold logic in a script |

- **[Required]** Do not write logic (calculations, input checks, state decisions) in a script inside a template (an inline `<script>` element, an `onclick` attribute, etc.). Put it in a module (a JavaScript file that the project's bundler builds), so that tests can import it.
  - A short startup that only finds elements and connects events to functions exported by a module may stay in the template.
- **[Required]** Logic builds its result from its arguments only. Do not read the DOM, global variables (`window`, etc.), the current time, or random values inside it, and do not call the server (`fetch`, etc.). The caller reads them first and passes them as arguments.
- **[Required]** The DOM side only reads values, passes them to the logic, and reflects the result. Write each event handler in the order: read from the DOM → call the logic → reflect the result in the DOM. Do not write conditions or calculations in the handler.
- **[Required]** Export the logic functions from the module. Do not leave them as closures inside an event handler or as global functions, because tests cannot call them.
- **[Required]** Make an input check take the value as the DOM gives it (a string). Converting the string to a number is part of the check, so the unit tests can cover empty strings, spaces, full-width digits, decimals, and negative numbers.
- **[Required]** Logic returns values, not display text. Choose the text of messages and confirmation dialogs on the DOM side (or take it from the template).
- **[Required]** A check in the browser is for the user's convenience. The server checks the same input again, and the server's result is the one that counts. When the browser shows a value that the server also calculates (a total, a remaining amount, etc.), check that the two agree in an [E2E test](./testing/E2E_TEST.md).

```js
// Bad: the handler reads the DOM, checks, calculates, and writes, all in a script in the template
$('.priority-unit').on('input', function () {
    let total = 0;
    $('.priority-unit').each(function () {
        const v = parseInt($(this).val(), 10);
        if (!isNaN(v) && v > 0) total += v;          // check and calculate inside the handler
    });
    $('#total').text(total);
    $('#confirm').prop('disabled', total === 0 || total > Number($('#max').val()));
});

// Good: logic in a module, unit-tested without the DOM
// lottery.js
export function parseUnit(raw) {                      // check: takes the string the DOM gives
    if (!/^[0-9]+$/.test(raw)) return { ok: false, error: 'not_integer' };
    return { ok: true, value: Number(raw) };
}
export function totalUnits(raws) {                    // calculation: arguments in, result out
    return raws.map(parseUnit).filter((r) => r.ok).reduce((sum, r) => sum + r.value, 0);
}
export function canConfirm(total, max) {              // state decision: returns a boolean
    return total > 0 && total <= max;
}

// lottery-page.js (DOM): read → logic → reflect
import { totalUnits, canConfirm } from './lottery.js';
export function refresh(root, max) {
    const raws = [...root.querySelectorAll('.priority-unit')].map((el) => el.value);
    const total = totalUnits(raws);
    root.querySelector('#total').textContent = String(total);
    root.querySelector('#confirm').disabled = !canConfirm(total, max);
}
```

## 2. Passing Values from the Server

- **[Required]** Pass the values the script needs from the server as data attributes on elements, or as JSON in a `<script type="application/json">` element, and read them in the startup. Do not write server values into JavaScript code (`const max = <value written by the template>;`). The value is not escaped for JavaScript, and the code cannot be loaded by tests because it only exists after the template is rendered.
- **[Recommended]** Use data attributes for values that belong to one element (the units applied for in one row, etc.), and JSON for values used by the whole page (settings, lists, etc.).
- **[Required]** Pass values the script calculates with as plain values (numbers, booleans, dates in ISO 8601), not as strings formatted for display. When the script shows a value it calculated, it formats the value itself.
- How to output data attributes and JSON safely depends on the framework (for Laravel, [View](./laravel/VIEW.md#3-passing-values-to-scripts)).

## 3. Testing

- **[Required]** Cover the branches and boundary values of the logic with JavaScript unit tests, and check the DOM side with a DOM implementation for tests such as jsdom (see [Unit Test Guidelines](./testing/UNIT_TEST.md#frontend-script-tests)).
- **[Required]** Check that the browser and the server work together (the total on the screen matches the server's result, etc.) with [E2E tests](./testing/E2E_TEST.md).
- **[Required]** Do not treat a server-side test that searches the HTML for fragments of a script as a check of the script's behavior (see [Feature Test Guidelines](./testing/FEATURE_TEST.md#what-feature-tests-do-not-check)).
