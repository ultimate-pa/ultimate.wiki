## Deviations 
We deviate from the [original Boogie specification](http://research.microsoft.com/en-us/um/people/leino/papers/krml178.pdf) as follows.
* We extended Boogie by structs (see Markus Lindemann master thesis, or an [example that illustrates the extension](https://github.com/ultimate-pa/ultimate/blob/dev/trunk/examples/programs/regression/bpl/Struct01.bpl)).
* We extended Boogie by reals (according to the extension [proposed by Rustan](http://boogie.codeplex.com/discussions/397357))
* According to the Boogie specification the operators for division `/` and modulo `%` do not have a meaning. We use a fixed semantics, namely the euclidean division (as used in SMT-LIB2)
* If the program has a procedure with the identifier `ULTIMATE.start`, Ultimate Automizer will consider only program executions that start in this procedure.

## Directives
* If a function `func` has the attribute `{:inline true}` the BoogiePreprocessor will inline this function (in case the function has a body).
* If a function `func` has the attribute `{:builtin "foo"}` the RCFGBuilder will
  * assume that the SMT-LIB logic that the user selected has a function `foo`
  * translate the function `func` to an SMT function with the name `foo`.
* If a function `func` has the attribute `{:overapproximation "bar"}` our model checkers will never output a counterexample that contains `func`. Instead our model checkers might say unknown and that an overapproximation of `bar` is the reason for saying unknown.
* If a function `func` has the attribute `{:indices k_1 k_2 ... k_n}` where each `k_i` is an `IntegerLiteral` the RCFGBuilder will translate `func` to an SMT function that has the indices `k_1 k_2 ... k_n`.
