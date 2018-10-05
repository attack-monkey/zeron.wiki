Since Zeron relies heavily on the ids of DOM elements, it would be nice if we could somehow ensure that the ids were unique.

## Create a DOM Map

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