In [Getting Functional](https://github.com/attack-monkey/zeron/wiki/Getting-Functional) we saw how to start moving data asynchronously using Rxjs. Rxjs is great for this type of data flow. In 'Getting Functional' we used a pretty straight-forward flow where data was piped from one operator to the next. While the data flow was asynchronous, there wasn't much complexity.

Zeron also uses another async data flow concept called an **engine**. Engines, once started produce values indefinitely until they are turned off (or go into an inactive state).

We are going to make an _Engine_ that emits numbers at intervals until a stop button is pressed...

To begin, we'll create a simple 'click' function that uses Zeron's `engine` function. 

`engine()` returns two new functions - `start` and `stop`.

`engine().start(substate, engineFunction)` will check if the engine is already running. If it is running, then all good - nothing to do. If it isn't running, then it will start. the `engineFunction` passed into it. Note the `substate` passed in. `engine()` will use this `substate` to record the following meta-data:

`active: boolean` is used to determine whether the engine is running or not.
`nextAction: 'stop' | undefined ` is used to trigger the engine to turn off.

```javascript

export function onClick_EmitNumsForName() {
    fromEvent($('#button', 'click')
        .subscribe(() => {
            engine().start('numberEmitter', numberEmitterFunction);
        });
}

```

... The actual `numberEmitterFunction` function looks like...

```javascript

function numberEmitterFunction() {
  interval(2000)
    .pipe( takeWhile(keepRunning) )
    .subscribe(v => {
      state().set(iu(getState(), 'numberEmitter/value', v));
      someComponent(getState().numberEmitter.value);
  });
}

```

So... every 2 seconds (until `keepRunning` == false) an incremental number is set in state/numberEmitter/value, and someComponent is updated with this value. Using `takeWhile` automatically shuts down the otherwise infinite Observable, when a certain condition is met. Let's look at this condition...

```javascript

function keepRunning(): boolean {
    // if the nextAction has been set to stop...
    if (getState().numberEmitter.nextAction === 'stop' ) {
        // ... then set the active state to false... 
        state().set(iu(getState(), 'numberEmitter/active', false));
        // ... and return false, so the `takeWhile` operator stops the Observable from running
        return false;
    } else {
        // Otherwise return true and keep the engine running
        return true;
    };
}

```

Not surprisingly if state/numberEmitter/nextAction is set to 'stop' the function will return false. So when `takeWhile(keepRunning)` is processed and gets a result of false, the Observable stops emitting numbers. Note that state/numberEmitter/active is also set to false to indicate that the engine is no longer running.

Finally we just need a button connected to a function that sets state/numberEmitter/nextAction to 'stop'... which is just what `engine().stop(substate)` does...

```javascript

export function onClick_StopEmittingNumbers() {
    fromEvent(document.querySelector('#stop-button'), 'click')
        .subscribe(() => {
            engine().stop('numberEmitter');
        });
}

```

... and boom! we have an engine.

Note that this engine would still run if the view changed, unless we added a conditional that also looked out for this behavior. 

Remember engines can often be powering multiple components, and may need to juggle a number of conditions to determine whether to shut down or keep running. Take for example an engine connected to a web-socket style API that emits value changes whenever the data in the API changes. Let's say that we have a number of components displaying this data. We want the web-socket to remain open and emit data changes, but only while at least one component is in view. One way to do this is simply check for the existence of ANY of the components using the engine. If there is at least one component using it - keep it running, otherwise tear it down.

## Purity

If you are used to using Angular, you'll be well aware of having multiple subscriptions to Observables, and then having to always unsubscribe onDestroy of a given component. Otherwise, the subscription will continue to fire and cause memory leaks. This is due to the object-oriented nature of Angular Components and Services.

Engines on the other hand, are self subscribing and self-destroying. They keep running until they no longer need to run. Upon each new value, the engine explicitly calls any components that need to know about the new value. Since Components are functions, they run and the view updates accordingly.

This is a far more functional approach and means that Observables never need to have multiple subscriptions, and the complexity of unsubscribes. 