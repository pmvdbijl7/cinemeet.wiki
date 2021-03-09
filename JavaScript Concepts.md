# Progressive Enhancement
**Progressive Enhancement** is a powerful methodology that allows Web developers to concentrate on building the best possible websites while balancing the issues inherent in those websites being accessed by multiple unknown user-agents.   

Progressive Enhancement (PE) is the principle of starting with a solid foundation and then adding enhancements to it if you know certain visiting user-agents can handle the improved experience. Part of the appeal of PE is the strength of the end result. PE forces you to initially plan out your project as a functional system using only the most basic of Web technologies. This means that you know you'll always have a strong foundation to fall back on as complexity is introduced to the project.
 
<img src="./images/progressive_enhancement.gif" alt="Progressive Enhancement cake example" />

A good example of how Progressive Enhancement works is shown in the image above. The first layer of the cake is clean, semantic HTML. This allows text-based, speech-based, antiquated and robotic user-agents to navigate the content of your website properly.

The second layer is CSS. This allows visual-based user-agents to display or alter the visual representation of your website's content.

The third layer is JavaScript. This allows user-agents that are capable of using it to provide your users with enhanced usability.

### Resources Used
+ Sam Dwyer, S. D. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/
+ Progressive Enhancement. (2017, 15 februari). [Illustratie]. Shopify. https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_hero_e1db29d2-6a0e-4df9-8ed9-5888d27940e0.gif?v=1487161323

# Scope
A scope in JavaScript defines what variables you have access to. There are two kinds of scope - global scope and local scope.
+ Global scope are the variables who are declared outside of a block
+ Local scope are the variables who are  declared inside of a block

## Global Scope
If a variable is declared outside of all functions or curly braces (`{}`), it is said to be defined in the **global scope**.
```js
const globalVariable = 'an example';
```
Once you've declared a global variable, you can use that variable anywhere in your code, even in functions.
```js
// Define Global Variable
const firstname = 'Patrick';

// Use Global Variable in a Function
function introduce() {
    console.log('My name is ' + firstname);
}
```
Although you can declare variables in the global scope, it is advised not to. This is because there is a chance of naming collisions, where two or more variables are named the same. So you should always declare local variables, not global variables.

## Local Scope
Variables that are usable only in a specific part of your code are considered to be in a local scope. These variables are also called **local variables**. In JavaScript there are two kinds of local scope: function scope and block scope.

### Function Scope
When you declare a variable in a function, you can access this variable only within the function. You can't get this variable once you get out of it.
```js
// Define firstname Variable Inside Function
function introduce() {
    const firstname = 'Patrick';
    console.log('My name is ' + firstname);
}

// Call the Function
introduce();
```

### Block Scope
When you declare a variable with `const` or `let` within a curly brace (`{}`), you can access this variable only within that curly brace.
```js
// Scoping Firstname to the Curly Brace
{
    const firstname = 'Patrick';
    console.log('My name is ' + firstname);
}

// This console.log Gives an Error "firstname not defined"
console.log(firstname);
```
The block scope is a subset of a function scope since functions need to be declared with curly braces (unless you're using arrow functions with an implicit return).

### Resources Used
+ Liew, Z. (2019, 17 januari). JavaScript Scope and Closures. CSS-Tricks. https://css-tricks.com/javascript-scope-closures/

# Context
Context is always the value of the `this` keyword which is a reference to the object that "owns" the currently executing code or the function where it's looked at. We know that `window` is a global object in the browser so if we type `this` in the console and it should return window object, which it does.

### 'Use Strict' Context
When using `use strict` in a function, the context i.e. this keyword behaves differently. Context remains whatever it was called upon.
```js
function func() {
    'use strict';
    return this;
}
```

### Arrow Function Context
Arrow functions work differently from regular functions in terms of context. `this` will always refer to the lexical scope, i.e. `this` retains the value of the enclosing lexical context's.
```js
const a = () => {
    return this;
}
```

### Object's Prototype Chain Context
Context follows the same rule, i.e. if the function is on an object's prototype chain, `this` refers to the object the method was called on.
```js
var obj = {
    func: function() {
        return this.x;
    }
}
```

### Event Handlers Context
The context in case event handlers refers to the element that received the event. Here we added a jquery click event on body tag of the DOM, and we can see that the context returns the body elment.
```js
$('body').on('click', function(e) {
    console.log(this);
    console.log(this === window);
    console.log(e.currentTarget === this);
});
```

### Execution Context
Execution context is the 'environment' or scope in which a function executes in. Every time a function is called, a new execution context is created. Every call to an execution context has 2 stages:
1. Creation - when the function is called
2. Activation - when the function is executed

The value of `this` is determined at creation phase, not at the time of execution. However, `this` determination rule remains the same.

### How To Explicitly Change The Context?
We can dynamically change the context of any method by using either the `call()`, `apply()` or `bind()` method.

**Call** - The very first argument `call` takes in is context you want to use. Afterward, you can pass in any number of comma-seperated values.
```js
foo.call(context, param1, param2, param3);
```

**Apply** - This is the same as `call` but differs in the sense of no. of argument. Apply only support 2 arguments, context and an array of values.
```js
foo.apply(context, [param1, param2, param3]);
```

**Bind** - Bind returns a new function which is permanently bound to the first argument of `bind` regardless of how the function is being used. `bind` does not invoke the bound function immediately, rather it returns a new function we can run later.

### Resources Used
+ Gupta, D. (2019, 26 december). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Medium. https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786

# Hoisting
Hoisting is a JavaScript mechanism where variables and function declarations are moved to the top of their scope before code execution. Inevitably, this means that no matter where functions and variables are declared, they are moved to the top of their scope regardless of whether their scope is global or local. For example:
```js
var firstname; // Declare firstname
firstname = 'Patrick'; // Assign Patrick to firstname

elem - document.getElementById('firstname'); // Find element
elem.innerHTML = firstname;                  // Display firstname in the element
```

Variables defined with `let` and `const` are hoisted to the top of the block, but not _initialized_. This means that the block of code is aware of the variable, but it cannot be used until it has been declared.

Using a `let` variable before it is declared will result in a `ReferenceError`. The variable is in a "temporal dead zone" from the start of the block until it is declared.
```js
// This will result in a ReferenceError
firstname =  'Patrick'; 
let firstname;
```

Using a `const` variable before it is declared, is a syntax error, so the code will simply not run.
```js
// This code will not run
firstname = 'Patrick';
const firstname;
```

To many developers hoisting is an unknown or overlooked behavior of JavaScript. If a developer doesn't understand hoisting, programs may contain bugs. To avoid bugs, **always declare all variables at the beginning of every scope**.

### Resources Used
+ JavaScript Hoisting. (z.d.). W3Schools. https://www.w3schools.com/js/js_hoisting.asp
+ Wakio, M. (2021, 25 februari). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript

# Closures
A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, a closure gives you access to an outer function's scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time.

Below you can see `init()` creates a local variable called `firstname` and a function called `displayFirstname()`. The `displayFirstname()` function is an inner function that is defined inside `init()` and is available only within the body of the `init()` function. Note that the `displayFirstname()` function has no local variables of its own. However, since inner functions have access to the variables of outer functions, `displayFirstname()` can access the variable `firstname` declared in the parent function, `init()`.
```js
function init() {
    var firstname = 'Patrick'; // Firstname is a local variable created by init
    function displayFirstname() { // displayFirstname() is the inner function, a closure
        alert(firstname); // User variable declared in the parent function
    }
    displayFirstname();
}
init();
```

Running the code below here has exactly the same effect as the previous example of the `init()` function above. What's different is that the `displayFirstname()` inner function is returned from the outer function before being executed.
```js
function makeFunc() {
    var firstname = 'Patrick';
    function displayFirstname() {
        alert(firstname);
    }
    return displayFirstname;
}

var myFunc = makeFunc();
myFunc();
```

Closures are useful because they let you associate data with a function that operates on that data. This has obvious parallels to object-oriented programming, where objects allow you to associate data with on or more methods. Consequently, you can use a closure anywhere that you might normally use an object with only a single method.

### Resources Used
+ Closures - JavaScript | MDN. (2021, 19 februari). Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures