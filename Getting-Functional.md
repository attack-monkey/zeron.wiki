### Reactive and Functional Libraries

While Zeron encourages functional javascript over object oriented, it is not in itself a functional / reactive library. Look at using a library such as Rxjs for Reactive Programming (especially for managing events) and a library such as Ramda for Functional Programming (especially for managing data transformation)

## Where to store functions

In Zeron, it is common for a component to have a `functions.ts` file for the functions that are only relevant to the given component. Such a file may contain several small functions. If this file starts getting too big, it may be worth splitting into several files - grouping them by like functions.

eg.

```
/components
  /hello
    - hello.component.ts
    - template.ts
    - functions.ts

```

or...

```
/components
  /hello
    - hello.component.ts
    - template.ts
    - event.functions.ts
    - transformation.functions.ts

```

Most of the time however, functions can be made to be reusable across many parts of an application. For these cases it is good practice to move such functions to a `/functions` directory for easy sharing. Ideally each function should have it's own file  _someThingMeaningful_.function.ts

## Barrel files

When you have many function files, it can become a little tedious writing many import statements. Barrel files solve this issue by exporting many files as a single file export.

eg.

```javascript

// barrel.ts

export * from "./functions/get-params.function";
export * from "./functions/component.function";
export * from "./functions/getUniqueId.function";

```

```javascript

// Now we can import from one file...

import { getParams, component, getUniqueId } from '.../barrel.ts'

```

## State and Function

Zeron encourages state to be separate from function as much as possible, eg.

```javascript

// This function is stateless - It only relies on the state that is passed into it.
// It doesn't reference any outside state.
// It doesn't store state.

function add(a, b) {
  return a + b;
}

```

Which allows us to use Zeron's Store to hold and manage state, while keeping functions stateless...

```javascript

// Set initial state

state().set({
  a: 1,
  b: 3
});

// Pass a and b from our current state into the stateless `add` function
const aPlusB = add(getState('a'), getState('b'));

// Now immutably generate a new working state saving aPlusB into c
const workingState = iu(
  getState(),
  'c',
  aPlusB
);

// and save as the new current state
state().set(workingState);

// Our new current state is { a: 1, b: 3, c: 4}
console.log(getState());

// This function is stateless - It only relies on the state that is passed into it.
// It doesn't reference any outside state.
// It doesn't store state.

function add(a, b) {
  return a + b;
}

```