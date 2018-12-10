# Introduction to the Topic

## Getting familiar with SMT-LIB

Ex 1.1: Download and run an SMT solver, e.g., Z3
https://github.com/Z3Prover/z3

In principle you could also use the web interface of Z3, but I presume it is 
more convenient to have something that runs on your machine.

Ex 1.2 Write a bunch of SMT scripts that contain the check-sat command.
Writing SMT scripts is not easy. Start with the scripts from the Z3 web 
interface and modify them.
Use some formulas from you logics lecture. Use the get-model or the get-value 
command to get a satisfying assignment.
Note that you will not get a response if your formulas become difficult. 
Formulas with quantifiers are typically difficult.


## Getting familiar with the theory of arrays

Ex 2.1 Write a bunch of SMT scripts that use the theory of arrays. This means 
the scripts should contain "select" or "store" function symbols.

Ex 2.2 I think the following two facts are confusing.
* Arrays are often infinite. As soon as the Sort of the index is infinite the 
array has an infinite number of entries.
* Arrays are immutable. A "store" does not modify an array, it returns a new 
array.
In fact, I think it is questionable if "array" is the best name for this 
theory. Alternatively, one could have called it the theory of maps.
Use a quantifier to define an array that represents the function a_1(x)=x+1.
Use a quantifier to define an array that represents the function a_2(x)=2*x.
Define constant c and assert the formula a_1(c)=a_2(c). Is the SMT solver able 
to find a satisfying assignment for c?