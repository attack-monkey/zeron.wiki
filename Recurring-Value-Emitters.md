## Recurring Value Emitters

Recurring Value Emitters are observables that continue to emit values until they are shut down.

## Purity

If you are used to using Angular, you'll be well aware of needing to have multiple subscriptions to Observables, and then having to always unsubscribe onDestroy of a given component. Otherwise, the subscription will continue to fire and cause memory leaks. This is due to the object-oriented nature of Angular Components and Services.

Zeron on the other hand is functional and push-oriented. Instead of many components needing to subscribe to an observable, we can write observables that are self subscribing and self-destroying. They keep running until they no longer need to run. Upon each new value, the engine explicitly calls any components that need to know about the new value. Since Components are functions, they run and the view updates accordingly.

## Rxjs example

This Rxjs example uses the `takeWhile` operator to control whether or not the value emitter should be running. When `active` gets set to false, the observable will destroy itself.

```javascript

let active;

// Start the async value emitter

go();

// Wait for 4 seconds and then turn off

Rx.Observable.timer(4000).subscribe(() => { 
  stop();
  // Wait 2 seconds and turn back on
  Rx.Observable.timer(4000).subscribe(() => go());
});

function isActive() {
  return active;
}

function stop() {
  active = false;
}

function go() {
  active = true;
  Rx.Observable.interval(500)
    .takeWhile(isActive)
    .subscribe(val => console.log(val))
}

```