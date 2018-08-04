> Make sure that you've gone through 'Getting Started' so you have a basic project set up, along with an index.html.

Zeron stores state in one place; _the Store_

Store is an array of state history with `store().get(0)` being the current state, `store().get(1)` the previous state and so on. So when a new state is created it is `unshift`ed to the front of the stack.

Depending on the type of application that you're building, you may want to keep all previous states - or keep it limited to a certain number. If you are wanting to keep an infinite state history, consider using something like immutable.js to better manage the immutable data structure.

As a general safe rule, limiting it to 2 is good so we can compare new and previous state - something that is useful when determining whether or not to reload a component.

## Limit state history

```javascript

// index.ts

import { zeron } from 'zeron';

zeron.store().maxLength(2);

```

## Setting initial state

Next up, we want to load an initial state for an application. As an app grows, this initial state will be revisited many times, and we will probably end up moving it to it's own module. Note - that even though we use `zeron.state().set()`, it doesn't mutate the state - but rather `unshift`s the new state into the Store.

```javascript

// index.ts

import { zeron } from 'zeron';

zeron.store().maxLength(2);

zeron.state().set({
  greeting: 'hello world'
});

```

### Loading Reducers

Zeron works somewhat like Redux, with the idea of reducers and dispatching actions.

Reducers are the functions that change the state of application. 
The Reducer Map is an object of keys that each map to a Reducer function. 
For each key in the Reducer Map, there should be a corresponding key in State.

State currently has one key - `greeting`  
If we wanted to make a way to change the state of `greeting` we would create a `greeting` key in the Reducer Map and map it to a Reducer function responsible for changing the greeting state.

To create a Reducer Map, we create a new directory `/reducers` with a file `load-reducers.function.ts`.

```javascript

import { zeron } from 'zeron';

export function loadReducers(): void {
    zeron.reducers().set({
        greeting: () => {}
    });
}

```

Generally a file is created for each new reducer, so in the `/reducers` dir, create a new file - `greeting.reducer.ts`

```javascript

export function greeting(state, action) {
  switch (action.type) {
    default: return state;
  }
}

```

> Our `greeting` reducer isn't really doing anything at the moment. Notice that whatever state is passed into, it's just going to return the same thing back. That's all we want for now, as we'll cover reducers in more detail a little later.

... and map this function to the Reducer Map in `load-reducers.ts`

```javascript

import { zeron } from 'zeron';
import { greeting } from './greeting.reducer.ts';

export function loadReducers(): void {
    reducers().set({
        greeting: greeting
    });
}

```

Finally back in `index.ts` we call `loadReducers()`


```javascript

// index.ts

import { zeron } from 'zeron';
import { loadReducers } from './reducers/load-reducers.function.ts';

zeron.store().maxLength(2);

zeron.state().set({
  greeting: 'hello world'
});

loadReducers();

```

Now we're ready to call our first component...

[Creating Components](https://github.com/attack-monkey/zeron/wiki/Creating-Components)