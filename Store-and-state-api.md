The store/state api is in charge of managing state changes in the application.

Note that state doesn't really change, so much as new state unshifts onto a stack of previous states.

eg.

```

[current state] [previous state] [and so on ...]

```

When we use `state().set()` (or alias `setState()`) OR `state().update()` / `updateState()` we 'unshift' the new state onto the front of the stack...

```

** new state will go here ** [current state] [previous state] [and so on ...]

```

The whole stack is known as the **Store**.

You can access states with `store().get(0)` which is the current state, `store().get(1)` - the previous state and so on. Most of the time you'll be concerned with the current state - `store().get(0)`, where we use the more concise `state` api.

You can limit the stack size with `store().maxLength(2)` for example which will only keep the latest 2 states. In production you'll probably want to limit the stack size (or maybe not), however in development you may wish to debug a number of state changes and therefore increase the stack.

## State API

The state api is concerned with the current state.

`state().get()` and also `getState()` get the whole current state object.  
It is equivalent to `store().get(0)`.  
`state().get()` and `getState()` allow you to pass in an object-node as a parameter.

e.g. If we had an object of 

```
{
  my: {
    deeply: {
      nested: {
        object: 'value'
      }
    }
  }
};

```

using `getState('my/deeply/nested/object')` returns `'value'` and `getState('my/deeply/nested')` returns `{ object: 'value'}`.

`state().set()` and `setState()` takes an entire object and sets that as the new current state. It does this immutably by pushing the pre-existing current state from Store (0) to Store (1) and making the new object the new Store (0).

`state().update()` and `updateState()` like *set* also immutably update the state. However *update* takes both an object-node parameter AND a value. It immutably updates the state at the given node. If the node (or parent nodes) don't already exist, then they are created.

So... if our current state looks like


```
{
  my: {
    deeply: {
      nested: {
        object: 'value'
      }
    }
  }
};

```

and we did this

```

updateState('my/other', { object: 'value' });

```

Then the new current state will be

```

{
  my: {
    other: {
      object: 'value'
    },
    deeply: {
      nested: {
        object: 'value'
      }
    }
  }
};

```
