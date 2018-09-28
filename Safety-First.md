Whenever you extract user input - make sure that you sanitise it!

Zeron provides `getInput` which is used to extract and escape the value from an input field.

```javascript

getInput($('#some-field'));

```

> Note that `$` is a *jQuery-like* Zeron shorthand for `document.querySelector`.

You can also use `_escape(someText)` to escape a text string - which is useful if sanitising a request to the server.