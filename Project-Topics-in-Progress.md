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

## Loop Acceleration
Contact: [Daniel](https://github.com/danieldietsch) or [Matthias](https://github.com/Heizmann)

We fail to prove that the following program is incorrect, because we have to unroll the loop 10000 times until we find the error.

    i := 0;
    while (i<10000) {
         i++;
    }
    assert i==23;
Develop techniques that let us replace the loop by `i := 10000` and find the error immediately. See e.g., [2015FMSD - Kroening, Lewis, Weissenbacher - Under-Approximating Loops in C Programs for Fast Counterexample Detection](http://www.kroening.com/papers/fmsd2015.pdf),
[2012ISSTA - Strejcek,Trtik - Abstracting Path Conditions](http://dl.acm.org/citation.cfm?doid=2338965.2336772),
[2010CAV - Bozga,Iosif,Konecny - Fast Acceleration of Ultimately Periodic Relations](http://link.springer.com/chapter/10.1007%2F978-3-642-14295-6_23)


## Static Heap Separation through Pointer Analysis
Contact: [Alexander](http://swt.informatik.uni-freiburg.de/staff/nutz)

The memory model that is currently used by the C-to-Boogie-translation represents C's heap as one large Boogie array (to be precise one per Boogie type). This can cause inefficiency in various places in the verification. We want to apply pointer analysis to be able to split the heap representation into many arrays where we can always be sure which pointer accesses which array.

## Data flow graphs for parallel programs
Contact: [Alexander](https://github.com/alexandernutz)

Say we have a way of proving correctness of a program (+ property) given its data flow graph (DFG) which we call data flow proofs.

Given: a parallel program (+ property) P as a set of control flow graphs (one per thread)

Which ways to define the DFG of P are there? What is their effect on the proving power of the data flow proofs?

A trivial way that would retain full proving power is to take the DFG of the interleaving semantics (parallel product) of P (i.e. the CFG that represents all interleavings of the single threads' executions). However the parallel product's size is exponential in the number of threads. Is there a way to avoid this blow-up (at least in some cases)?
