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
            <input id="name-input" type="text" z-on="keyup" z-bind="name" params="['name-input']">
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

Note that in the `homeComponent` template, we are binding the input field to a name function. We're passing through the field's id on each keyup event.

So in `homeComponent` we need to set up our `zOn` function with our `name` method equipped to take the id. 

Inside, we create a function called `setName`. This function calls the `nameOutput` component with either the content of the input field or if that doesn't exist, it calls the `nameOutput` component with the default `getState().name`. 

Upon the initial load of the component, the `nameOutput` component is called with `getState().name`.

```javascript

import { zeron } from 'zeron';
import { template } from './template';
import { nameOutput } from './name-output/name-output.component';

export function homeComponent() {
    homeComponentInner(zeron);
}

export function homeComponentInner(z) {
    z.component(document.querySelector('#main-router-socket'), template());
    z.zOn('home-component', {
        name: (id) => {
            setName(z.getInput('#' + id));
            function setName(name) {
                nameOutput(name ? name : z.getState().name);
            };
        }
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

## Update 1.0.9

As of 1.0.9 we can simplify things by using `zOn`'s placeholders - VALUE and ID.

Now in the home component template, we can drop the id from the input field, and pass 'VALUE' as a param.

```javascript

// home component template

export function template() {
    return `
        <div id="home-component">
            <h1>Home</h1>
            <input type="text" z-on="keyup" z-bind="name" params="['VALUE']">
            <div id="name-output-socket"></div>
        </div>
    `;
}

```

This allows the value of the field to be passed to `name` as a `param`.

Now in the component, we can just write...

```javascript

import { zeron } from 'zeron';
import { template } from './template';
import { nameOutput } from './name-output/name-output.component';

export function homeComponent() {
    homeComponentInner(zeron);
}

export function homeComponentInner(z) {
    z.component(document.querySelector('#main-router-socket'), template());
    z.zOn('home-component', {
        name: (value) => {
            nameOutput(value ? value : z.getState().name);
        }
    });
    nameOutput(z.getState().name);
}

```

Done 👍 