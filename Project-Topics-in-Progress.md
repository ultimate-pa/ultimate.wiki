## Repeated Lipton Reduction in Trace Abstraction Refinement
Contact: [Dominik](http://swt.informatik.uni-freiburg.de/staff/klumpp)

[[Link to project page|Repeated-Lipton-Reduction-in-Trace-Abstraction-Refinement]]

## Sleep Set POR in Trace Abstraction Refinement
Contact: [Dominik](http://swt.informatik.uni-freiburg.de/staff/klumpp)

[[Link to project page|Sleep-Set-POR-in-Trace-Abstraction-Refinement]]

## Owicki-Gries Proofs
Contact: [Dominik](http://swt.informatik.uni-freiburg.de/staff/klumpp)

[[Link to project page|Owicki-Gries-Proofs]]

## Counting-Automata
Contact: [Matthias](http://swt.informatik.uni-freiburg.de/staff/heizmann)

[[Link to project page|Counting-Automata]]

## Constraint-based Invariant Synthesis
Contact: [Matthias](https://github.com/Heizmann)

[[Link to project page|Constraint-based-Invariant-Synthesis]]

## From Pthreads to Petri Nets
Contact: [Matthias](https://github.com/Heizmann)

[[Link to project page|From-Pthreads-to-Petri-Nets]]

## Partial Quantifier Elimination for the Theory of Arrays
Contact: [Matthias](https://github.com/Heizmann)

[[Link to project page|Partial-Quantifier-Elimination-for-the-Theory-of-Arrays]]

## PredicateTrie-based Predicate Unifier 
Contact: [Daniel](https://github.com/danieldietsch)

Description follows. 


## Implement "Property driven reachability"
Contact: [Daniel](https://github.com/danieldietsch)

* [Interpolating Property Directed Reachability](https://pdfs.semanticscholar.org/1791/885f1ee387f8112f29b7afebc49eb7f43053.pdf)
* [Efficient implementation of property directed reachability](http://www.cs.utexas.edu/users/hunt/FMCAD/fmcad11/papers/7.pdf)
* [IC3 - Flipping the E in ICE](https://link.springer.com/chapter/10.1007/978-3-319-52234-0_28)

Description follows. 


## Array Content Analysis for Abstract Interpretation
Contact: [Daniel](https://github.com/danieldietsch)

* [POPL11. Cousot, Cousot, Logozzo. A Parametric Segmentation Functor for Fully Automatic and Scalable Array Content Analysis.](https://www.di.ens.fr/~cousot/publications.www/CousotCousotLogozzo-POPL11-ACM-p105-118-2011.pdf)


## Bitvector to Integer translation
Translate a bitvector representation of a program into an integer representation of a program.
Contact: [Matthias](https://github.com/Heizmann)

[[Link to project page|Bitvector-to-Integer-Translation]]


## Pthreads support in Ultimate
Contact: [Matthias](https://github.com/Heizmann)
1. Develop an extension of Boogie that allows us to model concurrent programs
2. Translate C programs into the (extended Boogie)

[[Link to project page|ConcurrentBoogieAndPthreads]]


## Polyhedral Danger Invariants
Contact: [Matthias](https://github.com/Heizmann)

Transfer idea of [2016FM - David,Kesseli,Kroening,Lewis - Danger Invariants](www.kroening.com/papers/fm2016-danger.pdf) to polyhedral invariants and implement the approach in Ultimate.

[[Link to project page|PolyhedralDangerInvariants]]


## Error Localization
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/) and [Matthias](https://github.com/Heizmann)

[[Link to project page|Error-Localization]] <br />
[Link to the new webpage](https://numairmansur.github.io/faultlocalization///0086/01/01/opentasks/)


## Static Heap Separation through Pointer Analysis
Contact: [Alexander](http://swt.informatik.uni-freiburg.de/staff/nutz)

The memory model that is currently used by the C-to-Boogie-translation represents C's heap as one large Boogie array (to be precise one per Boogie type). This can cause inefficiency in various places in the verification. We want to apply pointer analysis to be able to split the heap representation into many arrays where we can always be sure which pointer accesses which array.


## Data flow graphs for parallel programs
Contact: [Alexander](https://github.com/alexandernutz)

Say we have a way of proving correctness of a program (+ property) given its data flow graph (DFG) which we call data flow proofs.

Given: a parallel program (+ property) P as a set of control flow graphs (one per thread)

Which ways to define the DFG of P are there? What is their effect on the proving power of the data flow proofs?

A trivial way that would retain full proving power is to take the DFG of the interleaving semantics (parallel product) of P (i.e. the CFG that represents all interleavings of the single threads' executions). However the parallel product's size is exponential in the number of threads. Is there a way to avoid this blow-up (at least in some cases)?
