One of the key practices in functional programming is to create more complex functions from smaller functions.

In Zeron, it is common for a component to also have a `.functions.ts` file for the functions that are only relevant to the given component, but to also have a `/functions` directory for all the shareable functions that you create along the way.

For example, we could create a reusable function that updates state in one function call...

```javascript

export function set(key, value) {
    state().set(
       iu(getState(), key, value)
    );
}

```

We could then use that function within another function. The function below is an `fromEvent` function that can be stored in a component's `.functions.ts` file.

```javascript

export function onKeyUpOfNameInputSetTempName() {
    fromEvent(document.querySelector('#name-input'), 'keyup')
        map(e => getInput('#name-input'))
        .subscribe(value => {
            set('tempName', value);
            nameOutput(value ? value : getState().name);
        });
}

```

Now in the `.component.ts` file we can just import and call `onKeyUpOfNameInputSetTempName()`

Rxjs and functional libraries such as Ramda have many pre-built functions for making it easy to _compose_ new functions. For example, below we use the Rxjs `pipe` function to combine `debounceTime` with the existing `map` function. `debounceTime` means that an event doesn't get passed to the next function, until the user stops key pressing for 1 second. Then the last event is `pipe`d to the `map` function which replaces the event with the value from the input field `#name-input`. Now the subscription gets the value passed to it instead of the event.

```javascript

export function onKeyUpOfNameInputSetTempName() {
    fromEvent(document.querySelector('#name-input'), 'keyup')
        .pipe(
            debounceTime(1000),
            map(e => getInput('#name-input'))
        )
        .subscribe(value => {
            set('tempName', value);
            nameOutput(value ? value : getState().name);
        });
}

```

While Rxjs is great for event streams like above, a functional library such as Ramda is great for transforming values to produce new values.