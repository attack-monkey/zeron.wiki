> Make sure that you've gone through 'Getting Started' so you have a basic project set up, along with an index.html.

Zeron stores state in one place; _the Store_

Store is an array of state history with `store().get(0)` being the current state, `store().get(1)` the previous state and so on. So when a new state is created it is `unshift`ed to the front of the stack.

Depending on the type of application that you're building, you may want to keep all previous states - or keep it limited to a certain number. If you are wanting to keep an infinite state history, consider using something like immutable.js to better manage the immutable data structure.

As a general safe rule, limiting it to 2 is good so we can compare new and previous state - something that is useful when determining whether or not to reload a component.

## Limit state history

```javascript

// index.ts

import { store } from "zeron/functions/store.function";

store().maxLength(2);

```

## Setting initial state

Next up, we want to load an initial state for an application. As an app grows, this initial state will be revisited many times, and we will probably end up moving it to it's own module. Note - that even though we use `zeron.state().set()`, it doesn't mutate the state - but rather `unshift`s the new state into the Store.

```javascript

// index.ts

import { state, store } from "zeron/functions/store.function";

store().maxLength(2);

state().set({
  greeting: 'hello world'
});

```

## Debug Mode

While developing, it's a good idea to have debug mode on, so that whenever state is updated, it is logged to the console. You can also use `zeron.debug().log()` like you would `console.logs`, however when debugging is set to off, the logs won't print.

```javascript

// index.ts
import { state, store } from "zeron/functions/store.function";
import { debug } from "zeron/functions/debug.function";

debug().on();

store().maxLength(2);

state().set({
  greeting: 'hello world'
});

```

Now we're ready to call our first component...

[Creating Components](https://github.com/attack-monkey/zeron/wiki/Creating-Components)