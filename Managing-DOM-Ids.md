Since Zeron relies heavily on the ids of DOM elements, it would be nice if we could somehow ensure that the ids were unique.

## Create a DOM map

Create a config file in `/configs/domMap.config.ts`

Here's an example...

```javascript

import { zeron } from "zeron";

export const domMap = {
    index: {
        entrySocket: {
            id: zeron.genId() + '-socket',
            viewPortComponent: {
                id: zeron.genId() + '-component',
                navBarSocket: {
                    id: zeron.genId() + '-socket',
                    nvaBarComponent: { id: zeron.genId() + '-component' }
                },
                mainRouterSocket: {
                    id: zeron.genId() + '-socket',
                    homeComponent: {
                        id: 'component-' + zeron.genId(),
                        nameInput: { id: 'input-' + zeron.genId() },
                        nameOutputSocket: { id: 'socket-' + zeron.genId() },
                        saveNameButton: { id: 'button-' + zeron.genId() }
                    },
                    thingsListComponent: { id: zeron.genId() }
                }
            }
        }
    }
};

```