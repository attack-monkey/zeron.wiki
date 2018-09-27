## Reactive and Functional Libraries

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

Which allows us to use Zeron's Store to hold and manage state, while keeping application functions stateless...

```javascript

// Set initial state

setState({
  a: 1,
  b: 3
});

// Pass a and b from our current state into the stateless `add` function
const aPlusB = add(getState('a'), getState('b'));

// and save as the new current state
updateState('c', aPlusB);

// Our new current state is { a: 1, b: 3, c: 4}
console.log(getState());

function add(a, b) {
  return a + b;
}

```

The `add` function is stateless. We get values from the state object using `getState()`. We update state with `updateState()`.

Any object can also be immutably updated using the `iu` function.

```javascript

const obj = {
  hello: 'world'
};

const newObj = iu(obj, 'hello', 'bob');

```

`newObj` is now

```

{
  hello: 'bob'
}

```

### Storing state outside of Store

It's ok to store state temporarily in constants within a function - especially if it makes readability easier.
As soon as the function completes - then the memory is released.

It's ok to store meta-state within a closure (as long as it IS meta-data).

eg.

```javascript

// This module manages it's own meta-state - latestId
// Nothing outside of this module needs to interact with it directly.

let latestId = 0;

export function idGen() {
	latestId++;
  	return latestId -1;
}

```

and now we can use the above as an incremental id generator...

```javascript

myId = idGen(); // 0
myNextId = idGen(); // 1

```

### Classes & Factories

There are times where you may need to use classes or factories, however - check that you're ONLY storing meta-state and not state that should belong to Zeron's Store.

eg. the following creates a Counter class that can be used to create counter instances. Each instance manages it's own state. 

```javascript

class Counter {
  constructor() {
    this.count = 0;
  }
  next() {
    this.count = this.count + 1;
  }
}

const myCounter = new Counter();
const anotherCounter = new Counter();


myCounter.next(); // 1
myCounter.next(); // 2
myCounter.next(); // 3

anotherCounter.next(); // 1
```
If the state within the instance is ONLY applicable to the inner workings of that instance - then all good.

**However** - the above could also be achieved by storing the counters in the Store and immutably updating them.

```javascript

updateState('counters', {
  counter1: 0,
  counter2: 0
});

updateState('counters/counter1', inc(getState('counters/counter1'))); // 1
updateState('counters/counter1', inc(getState('counters/counter1'))); // 2
updateState('counters/counter1', inc(getState('counters/counter1'))); // 3

updateState('counters/counter2', inc(getState('counters/counter2'))); // 1

function inc(v) { v + 1 };

```

This is immutable, keeps state in a single place, and separates state from function.

The three update statements for counter1 could also be condensed and only update state once...

```javascript

... 

updateState(
  'counters/counter1', 
  inc(inc(inc(getState('counters/counter1'))))
); // 3

...

```

We could also use Ramda (functional library) and write that as ...

```javascript

... 

updateState(
  'counters/counter1', 
  pipe(inc, inc, inc)(getState('counters/counter1'))
); // 3

...

```


