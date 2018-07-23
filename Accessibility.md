## Focus

* All page functionality should be available using the keyboard

* Page-specified shortcut keys and accesskeys do not conflict with existing browser and screen reader shortcuts

* Keyboard focus is never locked or trapped at one particular page element

* The reading and navigation order (determined by code order) is logical and intuitive.

You can move focus around the page using your keyboard:

* **TAB** will move focus forward
* **SHIFT - TAB** will move focus backwards
* **Arrow keys** can be used to navigate inside of a component

### Tab Index

Interactive HTML elements like **input**, **button** and **select** are implicitly focusable, meaning they are automatically in the tab order and they have built-in keyboard handling.

The [tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex) global attribute indicates if its element can be focused.

1. A negative value (usually `tabindex="-1"`) means that the element should be focusable, but should not be reachable via sequential keyboard navigation. It's mostly useful to create accessible widgets with JavaScript.

2. `tabindex="0"` means that the element should be focusable in sequential keyboard navigation, but its order is defined by the document's source order.

3. A positive value means the element should be focusable in sequential keyboard navigation, with its order defined by the value of the number. It is not recommended to give positive values to your elements. Instead, focus on writing them in a suitable DOM sequence.

The default tab order provided by the DOM position of native elements is convenient, but there are times when you'll want to modify the tab order. For these cases you can use the `tabindex` HTML attribute to explicitly [set an element's tab position](https://developers.google.com/web/fundamentals/accessibility/focus/using-tabindex).


***

Links

* [Web Content Accessibility Guidelines](https://www.w3.org/TR/WCAG20/)
* [Web Aim Checklist for WCAG 2.0](https://webaim.org/standards/wcag/checklist)
* [Focus Management](https://www.w3.org/TR/html5/editing.html#focus-management)
* [Using tabindex](https://developers.google.com/web/fundamentals/accessibility/focus/using-tabindex)