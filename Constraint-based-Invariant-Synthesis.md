# Introduction to the Topic

## 1. Getting familiar with SMT-LIB
[SMT-LIB](http://smtlib.org/) is a standard that defines how to work with [SMT formulas](https://en.wikipedia.org/wiki/Satisfiability_modulo_theories) on a computer.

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