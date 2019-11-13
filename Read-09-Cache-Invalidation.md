## Functional Programming
### Pure functions 
It returns the same result if given the same arguments, it does not cause any observable side effects.
Pure functions are easier to test, you can unit test pure functions with different contexts.
### Reading files
If our function reads external files, it's not a pure function---the files contents can change.
### Random number generation
Any function that relies on a random number generator cannot be pure.
### High-order functions
Is a function that takes one or more functions as arguments or returns a function as its result.  The doubleOperator function is a high-order function because it takes an operation function as an argument and uses it.

## Refactoring JavaScript
Your can use hash function, which mas and sets use under the surface, friendly words package.

