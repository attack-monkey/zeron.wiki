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
      <button id="push-me">push me</button>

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

import { zeron } from 'zeron';
import template from './template';
import { childComponent } from './child/child.component';
import { fromEvent } from "rxjs/internal/observable/fromEvent";


export function homeComponent() {
    return homeComponentInner(
        zeron.component,
        zeron.getState,
        zeron.state,
        zeron.zOn,
        template,
        childComponent
    );
}

export function homeComponentInner(
    component,
    getState,
    state,
    zOn,
    template,
    childComponent
) {
  component(
    document.querySelector('#entry-socket'),
    template(getState())
  );
  fromEvent(document.querySelector('#' + localDomMap.nameInput.id), 'keyup')
    .subscribe(() => {
      state().set({ greeting: 'hello bob' });
    });

  childComponent();
}

```

However, even though we push the button - and the state updates, our view stays the same :(

That's because zeron requires you to explicitly re-call components to change the view. It might sound like a bit of overhead, but it makes it super easy to make changes in other components - not just the component you're in.

However, in this case we do want to change the view of the component we're in. To do that, we can just recall our `homeComponent`.


```javascript

// home.component.ts

import { zeron } from 'zeron';
import template from './template';
import { childComponent } from './child/child.component';
import { fromEvent } from "rxjs/internal/observable/fromEvent";


export function homeComponent() {
    return homeComponentInner(
        zeron.component,
        zeron.getState,
        zeron.state,
        zeron.zOn,
        template,
        childComponent
    );
}

export function homeComponentInner(
    component,
    getState,
    state,
    zOn,
    template,
    childComponent
) {
  component(
    document.querySelector('#entry-socket'),
    template(getState())
  );
  fromEvent(document.querySelector('#' + localDomMap.nameInput.id), 'keyup')
    .subscribe(() => {
      state().set({ greeting: 'hello bob' });
      homeComponent();
    });

  childComponent();
}

```

Ok - now everything should be working as expected - but hang on, in 'Data flow Set Up' we created a `greeting` reducer that was meant to be responsible for changing the state of `greeting` - shouldn't we be using that. Yes we should - but first lets talk 'actions and dispatching'.

## Dispatching Actions

Zeron's mechanics works by dispatching actions to reducer functions.  
An **action** is just a JSON object - with a **type** and some other data.

Eg.

```

{ type: 'CHANGE_GREETING', to: 'hello bob' }

```

To dispatch an action - just call `zeron.dispatch`...

```

zeron.dispatch(zeron.getState(), { type: 'CHANGE_GREETING', to: 'hello bob' });

```

`dispatch` takes both a `state` argument and `action`. Now remember the Reducer Map from 'Data Flow Set Up'? Reducer Map is made up of a whole bunch of keys. Actually now it only contains one - `greeting`. 
So when `dispatch` is called, the following happens:

- For each key in the Reducer Map, the matching sub-state along with the action is passed to the dedicated reducer function mapped to that key. So when the `greeting` key is encountered in the Reducer Map, `zeron.getState().greeting` is passed to the `greeting` Reducer function along with the action.
- Each Reducer function then returns a new sub-state.
- All the sub-states are merged into one new 'working state'.

At this stage, the new state hasn't been stored, so it's only a 'working state'. To set it, we just use `state().set()`, which again doesn't actually set state - but instead makes a new 'Current State' by `unshift`ing it to the Store.

So we can now rewrite our `zOn` function like so...

```javascript

fromEvent(document.querySelector('#' + localDomMap.nameInput.id), 'keyup')
    .subscribe(() => {
      const workingState = dispatch(getState(), { type: 'CHANGE_GREETING', to: 'hello bob' });
      state().set(workingState);
      homeComponent();
    });

```

That's all good - but our Reducer Function doesn't actually do anything yet.

We can easily change that though...

```javascript

// greeting.reducer.ts

export function greeting(state, action) {
  switch (action.type) {
    case 'CHANGE_GREETING':
      return 'hello bob';
    default: return state;
  }
}

```

And now we're all done.

- We set up our project and initial state.
- We created a Reducer Map and a Reducer function.
- We created a `homeComponent` that calls a `childComponent`.
- We made sure that our Components were mockable.
- We bound a DOM event to a function that in turn dispatched an action to our Reducers.
- We made a Reducer function that returned a new sub-state for `greeting`.
- We updated the Current State with our Working State.
- We Re-ran the Component to update the view.