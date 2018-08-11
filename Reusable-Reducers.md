Reusable Reducers are a way of applying the same treatment to multiple sub-states. 

If our state is ...

```

{
  thing1: 'An apple',
  thing2: 'An orange'
}

```

... then the two sub-states are 'thing' and 'thing2'. Obviously there will be times when we want to treat two things in the same way. Another way to think about it (A more oo way), is that they are two instances of the same class.

Reducers can be made reusable for situations like these.

```javascript

export function set(state, action, key) {
    switch (action.type) {
        case 'SET':
            if (key === action.instance) {
                return action.value;
            } else {
                return state;
            }
        default: return state;
    }

}

```