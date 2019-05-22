The Idea of this project ist to combine the quantifier elimination of Ultimate with the SMTInterpol.

 
### Links:
* SMT-Comp 2019:
https://smt-comp.github.io/2019/index.html

* Benchmarks(Non incremental):
http://smtlib.cs.uiowa.edu/benchmarks.shtml

* StarExec:
https://www.starexec.org

### Files:
* UltimateEliminator
* QuantifierOverapproximatingSolver
* SmtParser 
* UltimateEliminatorSmtcomp2019 

## Acitivate Ultimate Eliminator:
Change "boolean inUltimateEliminatorMode = false;" in SmtParser to "true".
**TODO**: Use the Preference Page of the SmtParser Plugin.

## Benchmark Tests:
Run UltimateEliminatorSmtcomp2019 as "JUnit Plug-in Test".
This will run UltiamteEliminator on SMT-Comp 2019 Benchmarks.
The Benchmarks used in UltimateEliminatorSmtcomp2019 need to be in the Folder "examples/local/2019smtcomp/".
The result is written in a new File in this Folder:
"ultimate/surefirereports/de.uni_freiburg.informatik.ultimate.ultimatetest.suites.traceabstraction.UltimateEliminatorSmtcomp2019/"

# Ultimate Eliminator Problem:
The quantifierelimination itself could use SMT-Solver.
We have to make sure the quantifierelimination can only assert quantifier free Terms.

## Solution 1:
Ignore the assertion if the term is quantified.

## Solution 2:
If the formula is not quantifier free, we overaproximate the asserted Term. 
This means we try to find a formula _F'_ for a formula _F_ so that
the implikation F ==> F' applies.
F and F' are not equivalent, therefor if check-sat returns "sat" we have to return "unknown" instead.

### Overapproximation
1. Quantifier Pusher, replace qunatified subterms with "true".
2. Simple Skolemization:
   If the first quantifier block is exist quantified, we replace the quantified variables with constants.
 
## Optimizations:
* Try SMT-Solver before quantifier elimination.
* assert all quantifier free formulas first.