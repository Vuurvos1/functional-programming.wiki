# Functional Programming

Functional programming or FP for short is the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects.

## Functional Programming vocabulary

Some Functional Programming vocabulary

- Pure functions
- Function composition
- Shared state
- Mutating state
- Side effects

### Pure functions

Pure functions have NO side effects and given the same input always returns the same output. A nice thing about this is that when a function is not in use it can be removed without affecting any other code.

### Function composition

Function composition is the process of combining/chaining two or more functions to perform some operation.

For example:

```js
const x = functionA(functionB());
```

### Shared state

The shared state is any variable or object that exists in a shared scope or as a property of an object being passed between scopes. A shared scope can include the global scope or closure scopes.
The problem with shared state is to understand the effects of a function. You have to know the entire history of every shared variable that the function uses or affects.

### Mutating state

The mutating state is the process of changing the value or an object over time after creation of this value of object.

For example:

```js
let x = 1;
// mutating the state of x
x = x + 1;
```

#### Immutable

Any object that can't be modified after it is created.

#### mutable

Any object that can be modified after it is created.

### Side effects

A side effect is any application state change that is observable outside the called function. Some side effect examples:

- Logging to the console
- Modifying global values
- Writing to a file
- Triggering any external process
- Calling any other function with side effects

## Advantages of Functional Programming

Some advantages of Functional Programming include

- Bug-free code
- Efficient parallel programming
- Efficiency
- Nested functions

## My functional patterns

I have a main funtion containing all the logic of the app

```js
async function mainCode() {
  // execute all main app logic here
}

mainCode();
```

all functions are split into modules which I can import in my main `index.js` file

```js
// importing modules containing functions
const getData = require('./modules/getData');
const dataHelper = require('./modules/dataHelpers');

async function mainCode() {
  const filePathParkeergebied = 'output/specificatiesParkeergebied.json';
  // use the getData module go load a local file
  const Parkeergebied = getData.getLocalData(filePathParkeergebied);

  // use the dataHelper module to get a geo location using an AreaId
  const u = dataHelper.getLocationByAreaId(Parkeergebied);
  console.log(u[0], u[1], u[2]);
}
```

Inside my modules I will then export the funtions

```js
/**
 * Fetch and return data from an api
 * @param {string} filePath - String containing file path to local data
 * @return {string} Data from local file
 */
const getLocalData = (filePath) => {
  // add ../ because this is one folder deeper than the usual file
  const data = require(`./../${filePath}`);
  return data;
};

module.exports = {
  getLocalData,
  // export more functions if needed
};
```

## Sources

Elliott, E. (2019, July 2). Master the JavaScript Interview: What is Functional Programming? Medium. https://link.medium.com/vHX7Nzr8o7

Tutorials Point. (n.d.). Functional Programming - Introduction - Tutorialspoint. https://www.tutorialspoint.com/functional_programming/functional_programming_introduction.htm

Wikipedia contributors. (2020, October 18). Functional programming. Wikipedia. https://en.wikipedia.org/wiki/Functional_programming
