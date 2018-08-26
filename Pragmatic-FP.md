So firstly, lets cover off what functional programming (FP) is - at it's most basic, and why it's worth embracing. 

In object oriented programming we create objects with properties and methods. We call the object's methods to change (or mutate) the object's properties. State is in essence bound to the object.

In FP state is passed into a function and a new state is returned, without mutating the input.

```javascript

const state1 = 1;
const state2 = increment(state1);

/*
 * state1 = 1
 * state2 = 2
 */

function increment(state) {
  try {
    return state + 1;
  }
  catch(e) {
    return undefined;
  }
}

```

Now we can clearly see how state has changed from state1 to state2, something that we can't really do in OO programming.

## Pure functions

A core concept of FP is the Pure Function. Our `increment` function above is pure because:

- It only uses the inputs that were supplied to it
- It doesn't mutate any inputs
- It doesn't create any side effects (eg. printing to console, sending email, etc.)
- It returns the same output, each time the same inputs are supplied

Because our increment function is pure, we know that every time we give it a 1, it will return a 2, and so on. Pure functions are easy to test because they always return the same result given a particular input.

In FP pure functions are often talked about, however in a pragmatic application-wide approach there are other very important function types too. The goal of P-FP (Pragmatic Functional Programming) is to strive to make functions predictable, testable, and isolated, while embracing the javascript-ness of javascript.

## Predictable Functions

If a function gets passed an unpredictable argument, then there is no way for it to be pure.

For example, lets say function A allows a function as an argument. The passed in function (function B) returns a result from an API GET call when called. Function A calls Function B - but has no way of knowing what the response will be and therefore is itself unpredictable.

Function A however, can easily be made predictable by passing it a mock version of Function B that is predictable. Functions can often be made predictable by mocking any unpredictable inputs and unit testing for the expected results.