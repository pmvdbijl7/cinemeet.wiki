# Progressive Enhancement
**Progressive Enhancement** is a powerful methodology that allows Web developers to concentrate on building the best possible websites while balancing the issues inherent in those websites being accessed by multiple unknown user-agents.   

Progressive Enhancement (PE) is the principle of starting with a solid foundation and then adding enhancements to it if you know certain visiting user-agents can handle the improved experience. Part of the appeal of PE is the strength of the end result. PE forces you to initially plan out your project as a functional system using only the most basic of Web technologies. This means that you know you'll always have a strong foundation to fall back on as complexity is introduced to the project.
 
<img src="./images/progressive_enhancement.gif" alt="Progressive Enhancement cake example" />

A good example of how Progressive Enhancement works is shown in the image above. The first layer of the cake is clean, semantic HTML. This allows text-based, speech-based, antiquated and robotic user-agents to navigate the content of your website properly.

The second layer is CSS. This allows visual-based user-agents to display or alter the visual representation of your website's content.

The third layer is JavaScript. This allows user-agents that are capable of using it to provide your users with enhanced usability.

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