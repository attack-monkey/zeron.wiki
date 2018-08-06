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

import { zeron } from 'zeron';
import template from './template';

export function homeComponent() {
    zeron.component(
      document.querySelector('#entry-socket'),
      template(zeron.getState())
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

import { zeron } from 'zeron';
import { loadReducers } from './reducers/load-reducers.function';
import { homeComponent } from './components/home/home.component';

zeron.store().maxLength(2);

zeron.state().set({
  greeting: 'hello world'
});

loadReducers();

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

import { zeron } from 'zeron';
import template from './template';
import { childComponent } from './child/child.component';

export function homeComponent() {
  zeron.component(
    document.querySelector('#entry-socket'),
    template(zeron.getState())
  );

  childComponent();
}

```

## Dependency Injection

Now our components are up and running, however if we went to test them, we'd have a bit of a problem. Since our components are not pure functions - they're difficult to mock out and therefore unpredictable and really un-testable. In Object Oriented frameworks like Angular, we'd use dependency injection, which would allow us to mock our inputs. Well it's no different here.

Since modules are so handy it makes sense to use them, but by doing so we add external dependencies and destroy any chance of writing pure (or at least predictable) functions. That's ok though, we're going to use a functional DI pattern to solve this problem. Below we've re-written the home component to have an outer and inner function.
The outer function is just a wrapper that returns the inner function, however it explicitly injects any dependencies. Now we can test our inner function by mocking any unpredictable dependencies such as `getState` and `childComponent`...

```javascript

// home.component.ts

import { zeron } from 'zeron';
import template from './template';
import { childComponent } from './child/child.component';

export function homeComponent() {
    return homeComponentInner(
        zeron.component,
        zeron.getState,
        template,
        childComponent
    );
}

export function homeComponentInner(
    component,
    getState,
    template,
    childComponent
) {
  component(
    document.querySelector('#entry-socket'),
    template(getState())
  );

  childComponent();
}

```

And of course - we do the same with childComponent.

Now that we've set up our basic data structure, and added some components - we should learn how to change the state of our application.

[Changing State](https://github.com/attack-monkey/zeron/wiki/Changing-State)