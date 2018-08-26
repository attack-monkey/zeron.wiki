Zeron uses push-state routing, which allows the app to change routes without reloading the whole page.
To use push-state routing we first need to use `<zeron-a></zeron-a>` tags instead of `<a></a>`.
This keeps the app from trying to reload the page.
To make the `zeron-a` tags work we also need to apply push-state routes to a component - like so...

```javascript

import { zeron } from 'zeron';
import { template } from './template';

export function myComponent() {
  myComponentInner(zeron);
}

export function myComponentInner(z) {
  z.component(document.querySelector('#my-socket'), template());
  z.pushStateRoutes('my-component'); // This will apply pushStateRoutes to <div id="my-component"></div>
}

```

Our `zeron-a` links are now working, but we also need a way to capture the route changes and do something about it.

In `index.ts` where we'd otherwise call our first component, we just need to wrap the first component with the following function...

```javascript

zeron.onRouteChange(viewPortComponent);

``` 

This will call `viewPortComponent` on first load, but also call it whenever a push or pop state occurs.

## Change the view based on the url

Lets say our `viewPortComponent` contains a socket `<div id="main-router-socket"></div>`. We want a different component to populate this socket depending on the url. 

To achieve this we simply load all the components that may populate the router and apply a 'run-shield' on each of them. This will mean that only the correct component will fire based on the conditions of the run-shield being met.

A Run-shield is basically just a fancy name for an `if` statement that only lets the component run if specific conditions are met. We can easily interrogate the url by using `urlSegments()` 

```javascript

import { zeron } from 'zeron';
import { template } from './template';

export function myComponent() {
  myComponentInner(zeron);
}

export function myComponentInner(z) {
  // This component will only run when route is /myRoute
  if (z.urlSegments()[1] === 'myRoute' && !z.urlSegments[2]) {
    // This component will be loaded into the main router socket
    z.component(document.querySelector('#main-router-socket'), template());
  }
}

```

## Logging

It's a good idea to put some debug logging on the routers, so they're easy to locate when debug mode is on.

It's best to put logging on both the components with the run-shields (since these are the actual components that load into the socket) as well as the parent _router_ component that calls them.
 