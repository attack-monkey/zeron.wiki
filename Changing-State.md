> This page replaces [Changing State (Archived)](https://github.com/attack-monkey/zeron/wiki/Changing-State-(Archived))

To change the state of our application, we first bind DOM events to functions within our components.
To do this we're going to import the **Rxjs** reactive programming library.

At the moment we have an initial state of 'hello world', which is displayed in our home component.

We'll now add a button to the component, that when pressed - changes the display to 'hello bob'.

----

First, add the button to the template.

```javascript

// template.ts

export default(state) => {
  return `
    <div id="home-component">
      <h1>${state.greeting}</h1>
      <button id="push-me" data-params="['hello bob']">push me</button>

      <div id="child-socket"></div>
    </div>
  `;
}

```

To bind events to functions, we first import Rxjs...

> Note: To do this follow the Rxjs guide for an up to date method for installation. At the time of writing, this required npm install of rxjs, rxjs-compat, and @reactivex/rxjs

We can now use fromEvent to capture the 'click' event from the button and do something with it

```javascript

// home.component.ts

import template from './template';
import { childComponent } from './child/child.component';
import { fromEvent } from "rxjs/internal/observable/fromEvent";
import { component } from 'zeron/functions/component.function';
import { getState, state } from 'zeron/functions/store.function';
import { $ } from 'zeron/functions/$.function';
import { getParams } from 'zeron/functions/get-params.function';


export function homeComponent() {
  component(
    $('#entry-socket'),
    template(getState())
  );
  fromEvent($('#push-me'), 'click')
    .subscribe(() => {
      state().set({ greeting: getParams($('#push-me'))[0] });
    });

  childComponent();
}

```

> `getParams` gets data from the `data-params` attribute of the passed in element. You'll notice that `data-params` is an array wrapped in double-quotes. `getParams` extracts this as an array. Since there is only one value, we can reference it with `getParams($('#push-me'))[0]`

However, even though we push the button - and the state updates, our view stays the same :(

That's because zeron requires you to explicitly re-call components to change the view. It might sound like a bit of overhead, but it makes it super easy to make changes in other components - not just the component you're in.

However, in this case we do want to change the view of the component we're in. To do that, we can just recall our `homeComponent`.


```javascript

// home.component.ts

import template from './template';
import { childComponent } from './child/child.component';
import { fromEvent } from "rxjs/internal/observable/fromEvent";
import { component } from 'zeron/functions/component.function';
import { getState, state } from 'zeron/functions/store.function';
import { $ } from 'zeron/functions/$.function';
import { getParams } from 'zeron/functions/get-params.function';


export function homeComponent() {
  component(
    $('#entry-socket'),
    template(getState())
  );
  fromEvent($('#push-me'), 'click')
    .subscribe(() => {
      state().set({ greeting: getParams($('#push-me'))[0] });
      homeComponent();
    });

  childComponent();
}

```

Now everything is working, however setting the entire state is going to get pretty hard to manage. It's easy when we're just setting `{ greeting: getParams($('#push-me')) }` but what happens when there are other values in state that we want to leave alone?

## Immutable Update

Zeron provides a nifty Immutable Update function that takes a state object, where in the object to update, and finally the value to update it to.

Now we can change ...

```javascript

...
state().set({ greeting: getParams($('#push-me'))[0] });
...

```

*To...*

```javascript

...
state().set(
  iu(
    getState(), 'greeting', getParams($('#push-me'))[0]
  )
);
...

```

Immutable Update (`iu`) takes three params:
- The starting object
- The node within the object to update
- The data to update the node with

It returns a new object.

So in the above, our starting object is `getState()`. We want to update the `greeting` node with `getParams($('#push-me'))[0]`. We then wrap this in `state().set()` to update the state.

If we needed to update a deeper node we can just write something like: 

```

iu(
  someObject, 'deep/node/to/update', updateValue
)

```

If deep/node/to/update doesn't exist `iu` creates it :)

And now we're all done.

- We set up our project and initial state.
- We created a `homeComponent` that calls a `childComponent`.
- We bound a DOM event to a function that updated state.
- We Re-ran the Component to update the view.