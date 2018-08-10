> This page replaces [Tutorial 3 (Archived)](https://github.com/attack-monkey/zeron/wiki/Tutorial-3:-Text-Inputs-(Archived)).

There is a classic framework demo where a user enters their name into a text field and it updates a line of text below it. We are going to recreate that.

So... let's say we've set up our project, including our `loadReducers` function.
We're now going to create a `homeComponent`.

We create the folder and files inside...

```

/components
  - home.component.ts
  - template.ts

```

It may seem logical to put the input field and the line of text into the home component, however since we are going to update the component on each key press, this will lose the focus on the text input. Instead we need to create a socket in our `homeComponent` template, and reload this child component on each key press. All this component will do is display the text from the input, unless there is no text, in which case it will display the default state.

So we need to create the child component ...

```

/components
  / home
    - home.component.ts
    - template.ts
    / name-output
      - name-output.component.ts

```

Our templates are going to look something like this...

```javascript

// home component template

export function template() {
    return `
        <div id="home-component">
            <h1>Home</h1>
            <input id="name-input" type="text"/>
            <div id="name-output-socket"></div>
        </div>
    `;
}

```

and since the `nameOutput` template is so small, we're just going to put it straight in our `nameOutput` component.

```javascript

import { zeron } from "zeron";

export function nameOutput(name) {
    return nameOutputInner(zeron, name);
}

export function nameOutputInner(z, name) {
    z.component(
        document.querySelector('#name-output-socket'),
        `<h2>${name}</h2>`
    )
}

```

Note - that we also want to make sure we have a starting state for `name`, so in `index.ts` ensure that name is set to 'bob'...

```javascript

zeron.state().set({
    name: 'bob'
});

```

So in `homeComponent` we need to use Rxjs's fromEvent to capture the 'keyup' event. 

Inside, we create a function called `setName`. This function calls the `nameOutput` component with either the content of the input field or if that doesn't exist, it calls the `nameOutput` component with the default `getState().name`. 

Upon the initial load of the component, the `nameOutput` component is called with `getState().name`.

```javascript

import { zeron } from 'zeron';
import { template } from './template';
import { nameOutput } from './name-output/name-output.component';
import { fromEvent } from "rxjs/internal/observable/fromEvent";

export function homeComponent() {
    homeComponentInner(zeron);
}

export function homeComponentInner(z) {
    z.component(document.querySelector('#main-router-socket'), template());
    fromEvent(document.querySelector('#name-input'), 'keyup')
        .subscribe(() => {
            const value = zeron.getInput('#name-input');
            nameOutput(value ? value : zeron.getState().name);
        });
    nameOutput(z.getState().name);
}

```

... And now everything should be working.

To save the name to state, we would do something like:

- Create a save button
- On button click - dispatch a SET_NAME action
- This would return the new working state with the new name
- Use `state().set(workingState)` to update the current state

## getInput

In our `homeComponent` we use `zeron.getInput()` to get the text from the input field. `getInput` actually escapes the content so that any &<>"'/`= characters are escaped. This is to prevent injection attacks from happening.

Done 👍 