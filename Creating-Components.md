In index.html we created a div with the id `entry-socket`. This socket is where the first component gets injected. 
Each component should be it's own module - in it's own folder, created in `/components` directory.

It's common to see a file set up something like -

```

/components
  /home
    - home.component.ts
    - template.ts
    /child
      - child.component.ts
      - template.ts
  /shared
    /some-shared-component
      - some-shared-component.component.ts
      - template.ts
```

Based on the above structure we can create a home component folder with component file and template inside...

```javascript

// home.component.ts

import { component } from "zeron/functions/component.function";
import { $ } from "zeron/functions/$.function";
import { getState } from "zeron/functions/get-state.function";
import template from './template';

export function homeComponent() {
   component(
      $('#entry-socket'),
      template(getState())
    );
}

```

```javascript

// template.ts

export default(state) => {
  return `
    <h1>${state.greeting}</h1>
  `;
}

```

In the `.component.ts` file, `component` takes in the socket and template as arguments. Template is is simply a string of html (or usually a function that returns a string of html) and this is what gets injected into the socket. It's common to pass current application state into the template function as is done above. To get the current application state, just use `getState()`.

> Note that `template` should be a pure function. It should only use arguments that are passed into it, and should always return the same value when passed the same inputs. It should also have no side-effects. In contrast, `component` loads html into a socket, which in itself is a side-effect - however, it is a very predictable side-effect (Since both the DOM node and the template are both arguments and the result is the template being injected into the DOM node).

Within `index.ts` now we just need to call our home component...

```javascript

// index.ts

...
import { homeComponent } from './components/home/home.component';

debug().on();

store().maxLength(2);

state().set({
  greeting: 'hello world'
});

homeComponent();

```

## Add a child component

To add a child component to our home component, we first need to include a socket in the home `template.ts`...

```javascript

// template.ts

export default(state) => {
  return `
    <h1>${state.greeting}</h1>
    <div id="child-socket"></div>
  `;
}

```

Add a `child` folder within the `home` component folder, again with a component file and template file.

To call the child component, import it into the home component and call it after the home component has loaded ...

```javascript

// home.component.ts

...
import { childComponent } from './child/child.component';

export function homeComponent() {
  component(
    $('#entry-socket'),
    template(getState())
  );

  childComponent();
}

```

Now that we've set up our basic data structure, and added some components - we should learn how to change the state of our application.

[Changing State](https://github.com/attack-monkey/zeron/wiki/Changing-State)