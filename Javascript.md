## Hoisting
Hoisting is a JavaScript mechanism where variables and function declarations are moved to the top of their scope before code execution regardless of whether their scope is global or local.
Every time you write a program in javascript, it runs in an environment and that environment is called **execution context**. There are two types of execution contexts:
1. Global Execution Context
2. Execution Context created every time after a function is created.
Every time a function is called the new execution context is pushed to the top of the global execution context, which makes an execution stack.

An undeclared variable is assigned the value undefined at execution and is also type undefined.
A ReferenceError is thrown when trying to access a previously undeclared variable.

Function declarations are hoisted and Function expressions are not .. gives typeError

