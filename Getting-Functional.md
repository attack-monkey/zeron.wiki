One of the key practices in functional programming is to create more complex functions from smaller functions.

In Zeron, it is common for a component to also have a `.functions.ts` file for the functions that are only relevant to the given component, but to also have a `/functions` directory for all the shareable functions that you create along the way.

For example, we could create a reusable function that combines dispatching an action to get a new working state, with the setting of that `workingState` to be the new current state...

```javscript

export function setTempName(value) {
    zeron.state().set(
      zeron.dispatch(zeron.getState(), { type: 'SET', instance: 'tempName', value: value })
    );
}

```

We could then use that function within another function. The function below is an `fromEvent` function that can be stored in a component's `.functions.ts` file.

```javascript

export function onKeyUpOfNameInputSetTempName() {
    fromEvent(document.querySelector('#name-input'), 'keyup')
        map(e => zeron.getInput('#name-input'))
        .subscribe(value => {
            setTempName(value);
            nameOutput(value ? value : zeron.getState().name);
        });
}

```

Now in the `.component.ts` file we can just import and call `onKeyUpOfNameInputSetTempName()`

Rxjs and functional libraries such as Ramda have many pre-built functions for making it easy to _compose_ new functions. For example, below we use the Rxjs `pipe` function to combine `debounceTime` with the existing `map` function. `debounceTime` means that an event doesn't get passed to the next function, until the user stops key pressing for 1 second. Then the last event is `pipe`d to the `map` function.

```javascript

export function onKeyUpOfNameInputSetTempName() {
    fromEvent(document.querySelector('#name-input'), 'keyup')
        .pipe(
            debounceTime(1000),
            map(e => zeron.getInput('#name-input'))
        )
        .subscribe(value => {
            setTempName(value);
            nameOutput(value ? value : zeron.getState().name);
        });
}

```

While Rxjs is great for event streams like above, a functional library such as Ramda is great for transforming values to produce new values. Rxjs is great for asynchronous event handling. Ramda is great for transforming values synchronously.