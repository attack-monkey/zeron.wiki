> In 2.4.0 Zeron introduced functions to aid in animated transitions

An animated transition is when you click on a link / button and the page transitions from one page to the next with an animation out and an animation back in.

For example: A fade out of page A **>** switch to page B in faded out state **>** fade in of page B

## Stateless Transitions

Zeron uses stateless 'transition' functions to handle animated transitions. These functions can be invoked and have the target(s) for transition passed in, along with the new route path. This keeps transitions reusable.

In index.ts we need to load the transition functions ready for invocation later in the program.

```javascript

// index.ts
import { state, store, getState } from "zeron/functions/store.function";
import { debug } from "zeron/functions/debug.function";
import { onRouteChange } from "zeron/functions/on-route-change.function";
import { viewPort } from "./components/view-port/view-port.component";
import { loadTransitions } from "./transitions/transitions-loader.function";

debug().on();

store().maxLength(2);

// Load page transition functions
loadTransitions();

state().set({
  greeting: 'hello world'
});

onRouteChange(viewPort);

```

We need to set up a directory to hold our loadTransitions function along with the actual transition functions...

```
/components
/transitions
  - loadTransitions.function.ts
  - fade.transition.ts
- index.ts
...

```

The loadTransitions function / module looks something like this...

```javascript

import { transitions } from "../node_modules/zeron/functions/transitions.function";
import { fadeTransition } from "./fade.transition";
import { debug } from "../node_modules/zeron/functions/debug.function";

export function loadTransitions() {
    debug().log('loading fade transition');
    transitions().set('fade', fadeTransition);
}

```

In the above we are just setting one function, however any number can be set at this point using `transitions().set('nameOfTransition', actualTransitionFunction)` one after the other.

`fadeTransition` looks like...

```javascript

import { $ } from "../node_modules/zeron/functions/$.function";
import { timer } from 'rxjs';
import { route } from "../node_modules/zeron/functions/route.function";

export function fadeTransition(path, data) {
    $(data.out.component).classList.remove("fade-in");
    $(data.out.component).classList.add("fade-out");
    timer(1000).subscribe(e => {
        route().pushState(path);
    })
}

```

Our fade transition accepts two arguments - path and data. `path` is the url to transition to, and `data` is any js object. Our fade transition expects our data object to contain `out.component` which will be the out going component to target with the animation. We are then simply adding the class `fade-out` and removing the class `fade-in` from the target component. This triggers the .fade-out css animation to occur on the target component.

We also use a timer observable set to 1000 ms at which time the url changes to the new path. This aligns with the .fade-out css animation also taking 1000ms to complete.

> Note there are many ways to incorporate animated transitions into this function. Above we are using css animations + a timer observable, but jQuery or any number of animation libraries could also be used.

You may notice that the above function only cares about fading out and then switching to the new url. It doesn't need to care about the fade-in as this is handled by the new route coming into view.

## The css

Below is the `.fade-out` and `.fade-in` css. Note that these css animations are also stateless, like the transition functions themselves. This allows the classes to be able to be applied to any DOM element.

```css

@keyframes fadeout {
    from {
        opacity: 1;
        visibility: visible;
    }
    to {
        opacity: 0;
        visibility: hidden;
    }
}
@keyframes fadein {
    from {
        opacity: 0;
        visibility: hidden;
    }
    to {
        opacity: 1;
        visibility: visible;
    }
}
.fade-out {
    animation-name: fadeout;
    animation-duration: 1s;
    animation-fill-mode: forwards;
}
.fade-in {
    animation-name: fadein;
    animation-duration: 1s;
    animation-fill-mode: forwards;
}

```

## Invoking the animated transition

In the 'Routing' section we introduced you to the `pushStateRoutes` function. To use transitions, we instead use `pushStateTransitions`. `pushStateTransitions` gets a DOM id passed into it, and then activates push state transitions for the entire contents of the DOM.

> Remember if you re-load a component, you'll also need to re-apply push state transitions for the component!

To use `pushStateTransitions`:

```javascript

import { component } from "zeron/functions/component.function";
import { $ } from "zeron/functions/$.function";
import { urlSegments } from "zeron/functions/url-segments.function";
import { debug } from "zeron/functions/debug.function";
import { homeTemplate } from "./home.template";
import { fromEvent } from "rxjs/internal/observable/fromEvent";
import { pushStateTransitions } from "zeron/functions/push-state-transitions.function";

export function homeComponent() {
    
    if (urlSegments()[1] === '') {
        debug().log('Route: / => homeComponent() Loaded...')
        component($('#main-router-socket'), homeTemplate(
            JSON.stringify({
                type: 'fade',
                out: {
                    component: '#home-component'
                }
            })
        ));
        pushStateTransitions('home-component');
    }
}

```

In the above, we apply `pushStateTransitions` to the whole of DOM node id="home-component".

In the template we are passing in a stringified object:

```

JSON.stringify({
    type: 'fade',
    out: {
        component: '#home-component'
    }
})

```

This string gets accepted as the parameter `transition`. It contains the information that our transition function above needs to run.

In the template, instead of using `<zeron-a href="...">` to push-state, we instead use `<zeron-t-a data-transition=${transition} href="...">` that calls the transition function, and the function itself uses `route().pushState()`.

The whole template looks like...

```html

export function homeTemplate(transition) { return `
<div id="home-component" class="jumbotron jumbotron-fluid fade-in">
    <div class="container">
        <div class="row">
            <div class="col-md-12">
                <h1 class="display-4">Hello, world!</h1>
                <p class="lead">Welcome to Zeron Transitions.
                    <br>Essentially the Zeron seed with transitions between pages.</p>
                <hr class="my-4">
                <p>Find out more by clicking ze button below.</p>
                <p class="lead">
                    <zeron-t-a data-transition=${transition} class="btn btn-primary btn-lg" href="/about" role="button">Learn more</zeron-t-a>
                </p>
            </div>
        </div>
    </div>
</div>

`; }

```

## And the magic...

We added `pushStateTransitions` functionality to our home-component, so that our `<zeron-t-a data-transition=${transition} href="...">` function wires up to the functions we loaded in the `loadTransitions` function.

The passed in stringified-object that the template receives contains `type` which corresponds to the transition name that we set in the `loadTransitions` function ... `transitions().set('fade', fadeTransition);` which in turn is bound to the `fadeTransition` function. So now clicking on `<zeron-t-a>` invokes `fadeTransition` and passes in the path (that it gets from `href="..."`) and data that it gets from data-transition=${transition}. This gives `fadeTransition` everything that it needs to create the transition.

Finally we add `.fade-in` class to the components that we want to use the fade in animation. When the new route loads, this class triggers a fade-in animation. Then when the `<zeron-t-a>` element is clicked, the fade-in is removed and replaced with fade-out. :boom:

## Seed project

If you clone the [Zeron Seed Project](https://github.com/attack-monkey/zeron-seed) and check-out fork/zeron-transitions, you will see an example of animated transitions in action.


