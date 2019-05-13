The Idea of this project ist to combine the quantifier elimination of Ultimate with the SMTInterpol.


# Links:
* SMT-Comp 2019:
https://smt-comp.github.io/2019/index.html

* Benchmarks(Non incremental):
http://smtlib.cs.uiowa.edu/benchmarks.shtml

* StarExec:
https://www.starexec.org

# Files:
* UltimateEliminator
* QuantifierOverapproximatingSolver
* SmtParser 
* UltimateEliminatorSmtcomp2019 

# Acitivate Ultimate Eliminator:
Change "boolean inUltimateEliminatorMode = false;" in SmtParser to "true".
**TODO**: Use the Preference Page of the SmtParser Plugin.

# Benchmark Tests:
Run UltimateEliminatorSmtcomp2019 as "JUnit Plug-in Test".
This will run UltiamteEliminator on Benchmarks.
The Benchmarks used in UltimateEliminatorSmtcomp2019 need to be in the Folder "examples/local/2019smtcomp/".
The result is written in a new File in this Folder:
"ultimate/surefirereports/de.uni_freiburg.informatik.ultimate.ultimatetest.suites.traceabstraction.UltimateEliminatorSmtcomp2019/"

# Problems / Optimizations:
The quantifierelimination itself could use SMT-Solver.
We have to make sure the quantifierelimination can only assert quantifier free Terms.
The Idea is to make a new File QuantifierIgnoringScript to ensure this.
If the formula is not quantifier free, QuantifierIgnoringScript will return "unknown" instead of "sat".
QuantifierIgnoringScript could:
1. Ignoriere alle assertTerm Aufrufe mit quantifizierten Formeln
2. Quantifier Pusher, replace qunatified subterms with "true".
3. retry to eliminate the quantifiers (Warning endless loop)
4. Skolemization

(atleast for existquantified formulas without alterning qunatifiers, maybe use uninterpreted
funktionsymbols, maybe use the Class SkolemNormalForm, uninterpreted
funktionsymbols only in UF logics)

More Optimizations:
* Try SMT-Solver before quantifier elimination.
* assert all quantifier free formulas first.