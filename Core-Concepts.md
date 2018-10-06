## Javascript templating

Most frontend frameworks invest a lot of energy into templates that bind to javascript in highly technical (*black magic*) ways. Zeron instead takes a different approach. Templates in Zeron are just javascript templates. 

As in...

```javascript

export const myTemplate = `<h1>hello world<h1>`;

```

It's not quite as magical as jsx or an angular template - but it's pretty easy to understand what's happening.

To make it more dynamic, we can do this...

```javascript

export function myTemplate (state) {
  return `<h1>${state.message}<h1>`;
}

```

So using out of the box javascript we can inject values into our template easily.

> When using an editor like vscode, you can easily switch the language detection to html, allowing for all the same auto-complete features that you'd get with a `.html`.

A component in Zeron basically consists of nesting a template in another html element (known as the socket).

Eg.

```javascript

// $('#some-div') is just a jQuery-like shorthand for document.querySelector('#some-div');
// The component function is equivalent to socket.innerHTML = myTemplate - with some extra checks in place.

component($('#some-div'), myTemplate);

```

It's also easy to see how a component could be made re-usable by allowing the caller to pass in a socket as an argument.

Then any special behaviour is placed on the component after the render. In 2018 - the optimal choice for event handling is something like Rxjs- but really it's up to you.

The component render and behaviour binding all takes place in a component-module - in it's own directory. This keeps everything nice and self contained, and makes more complex components easy to compose.

## Frontend as a Function

Take the following simple application.
It is essentially just a function - that calls other functions in a nested way until the function is finished.

That's all that Zeron is!

```javascript

myApp();

function myApp() {
    component1();
    component2();
}

function component1() {
  	console.log('component 1');
	component1Child1();
}

function component1Child1() {
    console.log('component 1 - child 1');
}

function component2() {
    console.log('component 2');
}

```

We could at this stage pass state into the top level call and reference it throughout our app in a *stateless* way.

```javascript

myApp({message: 'hello'});

function myApp(state) {
    component1(state);
    component2(state);
}

function component1(state) {
  	console.log(state.message + ' from component 1');
	component1Child1(state);
}

function component1Child1(state) {
    console.log(state.message + ' component 1 - child 1');
}

function component2(state) {
    console.log(state.message + ' component 2');
}

```

However as soon as we start using asynchronous event handling - the stateless approach no longer works. That's because each closure that gets formed when binding an event to function captures state at that point in time. When the event fires, state elsewhere may have changed - but the closure doesn't know that and so passes stale state elsewhere in the app.

Instead we can keep a single state instance outside of our core *Application as a function* and use a getter / setter approach to managing state.

```javascript

// ###### State Store ######

let state = { message: 'hello' };
function stateStore() {
    const methods = {
  	    get: () => state,
        set: newState => {
          state = newState;
        }
    };
  	return methods;
}

// ## End State Store ######

myApp();

// ## App as a function ####

function myApp() {
    component1();
    component2();
}

function component1() {
  	console.log(stateStore().get().message + ' from component 1');
	component1Child1();
}

function component1Child1() {
    console.log(stateStore().get().message + ' component 1 - child 1');
}

function component2() {
    console.log(stateStore().get().message + ' component 2');
  
    if (stateStore().get().message === 'hello') {
      setTimeout(() => {
        stateStore().set({message: 'good bye'});
        myApp();
      }, 1000);
    }
}


```

Our application can now always manage fresh state.

Our application as a function can now run getting and setting state in one place. When an event occurs where our application needs to update, either our whole App-as-a-function can be recalled, or individual components can be recalled. This is essentially how Zeron works.

Why not have multiple states? - [Read here](https://github.com/attack-monkey/zeron/wiki/Article:-Immutable-State-Stores).

But isn't managing state in one object difficult? - Not with [Zeron's Store / State API](https://github.com/attack-monkey/zeron/wiki/Store-and-state-api).

