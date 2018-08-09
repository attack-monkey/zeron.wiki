At the moment the the text from the input field is being displayed below.
If the input is deleted, the the text below defaults back to the `getState().name`.

We're now going to add a save button, so we can save the input.
This will make the saved text - the new default name.
We'll also store it in local storage - so that even when we reload the page, the saved name is remembered.

In the process, we're going to explore

- Passing data from the template into our zOn functions
- Creating Reusable Reducers
- Using the zeron.iu (Immutable Update) function to immutably update complex JSON objects
- Simplifying our Component logic by modularising our zOn functions
- Using a functional library such Ramda