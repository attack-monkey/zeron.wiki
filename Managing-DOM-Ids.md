Since Zeron relies heavily on the ids of DOM elements, it would be nice if we could somehow ensure that the ids were unique. There are several ways to achieve this.

## 1. Dynamic Ids

The easiest and preferred way to achieve this is to generate dynamic ids and store them to constants within the component-instance function.

eg. In the code below, the component-instance function is `homeComponent()`.

Here we create a dynamic id for a button element...

```javascript

// home.component.ts

import { component, getState, state, $, getParams } from 'zeron';
import template from './template';
import { childComponent } from './child/child.component';
import { fromEvent } from "rxjs/internal/observable/fromEvent";


export function homeComponent() {

  // genId() is an incremental counter across the entire application
  // It can be used to generate a unique sequential id at any time.

  const pushMe = 'button-' + genId(); // might create something like button-1

  // Now the rest of the component can refer to this unique DOM id

  component(
    $('#entry-socket'),
    // We can also pass the id into the template, so it too can refer to the same DOM id
    template(getState(), pushMe)
  );
  fromEvent($(`#${pushMe}`), 'click')
    .subscribe(() => {
      updateState('greeting', getParams($(`#${pushMe}`))[0]);
    });

  childComponent();
}

```

```javascript

// template.ts

export default(state, pushMe) => {
  return `
    <div id="home-component">
      <h1>${state.greeting}</h1>
      <button id="${pushMe}" data-params="['hello bob']">push me</button>

      <div id="child-socket"></div>
    </div>
  `;
}

```

Once the component function has run, the constant is destroyed - releasing it from memory. The DOM however has rendered the DOM with the dynamic id. Any closures that were created using the constant will too know what the id is. For example, the `fromEvent` still holds the `pushMe` constant within it's closure.

If we need to create a new button in the same component, we can create another constant ...

```javascript

const pushMe2 = 'button-' + genId(); // button-2

```

We know we can't create a constant with a duplicate name - so there's no fear of name duplication there. And even though we assign the result of the same function `'button-' + genId()`, the `genId()` part ensures that the id remains unique.

If we then move onto another component, we could again use...

```javascript

const pushMe = 'button-' + genId(); // button-3
const pushMe2 = 'button-' + genId(); // button-4

```

Since we're in a new component and the `const`'s are scope-bound to the function we can reuse the names. Once again - since the ids will be unique - everything holds together nicely.

> Note:
> Upon component re-render - the old id's are removed and replaced with new ones.
> DOM ids should only be referenced from within the component. 
> Nothing outside should interact with the internal workings of another component.


## 2. Create a DOM Map

This method is far more laborious and no longer recommended ...

Create a config file in `/configs/domMap.config.ts`

Here's an example...

```javascript

import { genId } from "zeron";

export const domMap = {
    index: {
        entrySocket: {
            id: 'socket-' + genId() ,
            viewPortComponent: {
                id: 'component-' + genId(),
                navBarSocket: {
                    id: 'socket-' + genId(),
                    nvaBarComponent: { id: 'component-' + genId() }
                },
                mainRouterSocket: {
                    id: 'socket-' + genId(),
                    homeComponent: {
                        id: 'component-' + genId(),
                        nameInput: { id: 'input-' + genId() },
                        nameOutputSocket: { id: 'socket-' + genId() },
                        saveNameButton: { id: 'button-' + genId() }
                    },
                    thingsListComponent: { id: genId() }
                }
            }
        }
    }
};

```

As you can see `domMap` is turned into a static config once the file runs. We use `zeron.genId()` to create a unique sequential id, that is appended to a string, and this becomes the id of the DOM element. The map follows the shape of the application.

## Reference the DOM Map

Now within a component, we can get the relevant section of the DOM map and use it throughout the component...

```javascript

...
const localDomMap = domMap.index.entrySocket.viewPortComponent.mainRouterSocket.homeComponent;
component($('#main-router-socket'), template(localDomMap));
...

```

... and in the template

```javascript

export function template(localDomMap) {
    return `
        <div id="${localDomMap.id}">
            <h1>Home</h1>
            <input id="${localDomMap.nameInput.id}" type="text">
            <div id="${localDomMap.nameOutputSocket.id}"></div>
            <button id="${localDomMap.saveNameButton.id}">Save</button>
        </div>
    `;
}

```

Using this method we can dynamically create the DOM ids once, and store it to a constant, which is then able to be used throughout the application.

This approach can be made simpler by
- Deconstructing the map into smaller more manageable pieces and then connecting into one master-map.
- Passing the relevant part of the localDomMap throughout the app.
  - Eg. In the first component, the whole map is passed in. Then `localDomMap[nextPart]` is passed down and so on.