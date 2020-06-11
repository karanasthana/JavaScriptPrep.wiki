## Hoisting
Hoisting is a JavaScript mechanism where variables and function declarations are moved to the top of their scope before code execution regardless of whether their scope is global or local.
Every time you write a program in javascript, it runs in an environment and that environment is called **execution context**. There are two types of execution contexts:
1. Global Execution Context
2. Execution Context created every time after a function is created.
Every time a function is called the new execution context is pushed to the top of the global execution context, which makes an execution stack.

An undeclared variable is assigned the value undefined at execution and is also type undefined.
A ReferenceError is thrown when trying to access a previously undeclared variable.

Function declarations are hoisted and Function expressions are not .. gives typeError

***

## JavaScript Functions
2 types of JS functions
1. Function declaration and 2. Function Expression
* The Function Declaration is created when JavaScript is preparing to start the script and is visible everywhere in it.
`function foo(){
}`
* Function Expressions are created when the execution reaches them.
`let foo = function(){
}`
Difference
* Syntax
* The main difference between a function expression and a function declaration is the function name, which can be omitted in function expressions to create anonymous functions.
* FE can be used as an IIFE.
*can't use function expression before creating them (because they are not hoisted).

***

## Closures
A closure is an inner function which gives you access to an outer function’s scope from inside. In JavaScript, closures are created every time a function is created, at function creation time.
A closure is the combination of a function and the lexical environment within which that function was declared. This environment consists of any local variables that were in-scope at the time the closure was created.

what happens internally is:
outer function execution goes into the execution stack first, then the variables goes into symbols table. Variable remains there till the execution of the function is completed. Then comes the inner function, it goes in execution stack and can access variable from symbols table. Once the execution of outer function is completed you can't access the variable outside.
Also, you can't access the variables declared inside the inner function.
`function runExecution() {
  var a = 10;
  function add(b){
    var b = 20;
    return a + b;
  }
  add();
}`