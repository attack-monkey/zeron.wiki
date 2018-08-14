> Reducers are no longer the best way to change state in Zeron. See [Changing State](https://github.com/attack-monkey/zeron/wiki/Changing-State).

Reusable Reducers are a way of applying the same treatment to multiple sub-states. 

If our state is ...

```

{
  thing1: 'An apple',
  thing2: 'An orange'
}

```

... then the two sub-states are 'thing' and 'thing2'. There will be times when we want to treat two things in the same way. Another way to think about it (A more oo way), is that they are two instances of the same class.

Reducers can be made reusable for situations like these.

```javascript

export function set(substate, action, key) {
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

The Reducer takes 3 arguments - substate, action, and key. While all Reducers need the substate and action passed through, the key is an optional third argument - that can be used to make Reducers reusable.

In our example of state, if thing1 were to be connected to the Reducer above, and we called 

```javascript

dispatch(zeron.getState(), { type: 'SET', instance: 'thing1', value: 'A carrot' });

```

... and our ReducerMap looked something like

```javascript

export function loadReducers(): void {
    zeron.reducers().set({
        thing1: set,
        thing2: set
    });
}

```

then `substate` would be `An apple`,  
`action` would be `{ type: 'SET', instance: 'thing1', value: 'A carrot' }` and  
`key` would be `thing1`.

The Reducer then `switch`es on `action.type` which is 'SET',  
then checks that the key (`thing1`) matches the passed in `action.instance` - which it does,  
and then returns a new state for `getState().thing1` which is `A carrot`.

If we instead called

```javascript

dispatch(zeron.getState(), { type: 'SET', instance: 'thing2', value: 'A potato' });

```

then `thing2` would be triggered instead of `thing1`