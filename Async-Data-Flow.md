In [Getting Functional](https://github.com/attack-monkey/zeron/wiki/Getting-Functional) we saw how to start moving data asynchronously using Rxjs. Rxjs is great for this type of data flow. In 'Getting Functional' we used a pretty straight-forward flow where data was piped from one function to the next. While the data flow was asynchronous, there wasn't much complexity.

Zeron also uses another async data flow concept called and **engine**. Engines, once started produce values indefinitely until they are turned off (or go into an inactive state).

We are going to make an _Engine_ that emits numbers at intervals until a stop button is pressed...

To begin, we'll create a simple 'click' function that simply checks if the engine is running. If it's not, then it will start.

```javascript

export function onClick_EmitNumsForName() {
    fromEvent(document.querySelector('#button', 'click')
        .subscribe(() => {
            // if not running => start
            if (!isRunning()) { startRunning(); }
        });
}

```

`isRunning` is just a simple function that returns whether or not the engine is running...

```javascript

function isRunning() { return zeron.getState().numberEmitter.active }

```

... and `startRunning` is a starting sequence to kick start the engine...

```javascript

function startRunning() {

  // Set any 'next' actions to to null, so the engine doesn't stop before it begins
  state().set(iu(getState(), 'numberEmitter/nextAction', null)); 

  // Set active to true to indicate that the engine is running
  state().set(iu(zeron.getState(), 'numberEmitter/active', true));

  // Start the numberEmitter
  startNumberEmitter();

}

```

... The actual `startNumberEmitter` function looks like...

```javascript

function startNumberEmitter() {
  interval(2000)
    .pipe( takeWhile(hasNotBeenShutDown) )
    .subscribe(v => {
      set('numberEmitter/value', v); // Using the set function from 'getting functional'
      someComponent(zeron.getState().numberEmitter.value);
  });
}

So... every 2 seconds (until `hasNotBeenShutDown` == true) an incremental number is set in state/numberEmitter/value, and someComponent is updated with this value. Using `takeWhile` automatically shuts down the otherwise infinite Observable, when a certain condition is met. Let's look at this condition...

```javascript

function hasNotBeenShutDown() {
  const res = zeron.getState().numberEmitter.nextAction !== 'shutDown';
  if (res) { state().set(iu(zeron.getState(), 'numberEmitter/active', false)); }
  return res;
}

```

Not surprisingly if state/numberEmitter/nextAction is set to 'shutDown' the function will return false. So when `takeWhile(hasNotBeenShutDown)` is processed and gets a result of false, the Observable stops emitting numbers. Note that state/numberEmitter/active is also set to false to indicate that the engine is no longer running.

Finally we just need a button connected to a function that sets state/numberEmitter/nextAction to 'shutDown'...



```javascript

export function onClick_StopEmittingNumbers(localDomMap) {
    fromEvent(document.querySelector('#' + localDomMap.stopNumbersButton.id), 'click')
        .subscribe(() => {
            set('numberEmitter/nextAction', 'shutDown'); // Using set function from 'getting functional'
        });
}

```

... and boom! we have an engine.

Note that this engine would still run if the view changed, unless we added a conditional that also looked out for this behavior. In such a case the `someComponent` would still be instructed to load on each interval, however would ONLY load if it's html-socket existed on the DOM. In the above example, it's a counter and so we want it to keep counting regardless of whether or not the component is in view.

Remember engines can often be powering multiple components, and may need to juggle a number of conditions to determine whether to shut down or keep running. Take for example an engine connected to a web-socket style API that emits value changes whenever the data in the API changes. Let's say that we have a number of components displaying this data. We want the web-socket to remain open and emit data changes, but only while at least one component is in view. One way to do this is simply check for the existence of ANY of the components using the engine. If there is at least one component using it - keep it running, otherwise tear it down.