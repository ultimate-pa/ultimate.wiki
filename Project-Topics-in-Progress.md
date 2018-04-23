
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


## Parse and preprocess multiple C files 
Contact: [Daniel](https://github.com/danieldietsch)

Ultimate relies on the [CDT](https://eclipse.org/cdt/) infrastructure to parse C files. But Ultimate currently supports only programs that are contained in a single file and are already preprocessed. 

Users expect program analysis tools to be able to analyze programs that are scattered over multiple files, e.g. source files and headers. Our target audience is usually familiar with command line tools and compilers, especially gcc. Our user interface should therefore be similar to gcc's command line interface (i.e., we may add options ff:or specifying files, headers and entry function separately). There are many examples of gcc's syntax for this, e.g. [this one](http://gribblelab.org/CBootcamp/12_Compiling_linking_Makefile_header_files.html).

The main goal of this project is making Ultimate's C interface able to create one analysable representation (one control flow graph) from a C program distributed over several input files and headers.

We expect that the main (early) work will be research regarding the inner workings of CDT. You can see how we currently use CDT in the class [`CDTParser`](../blob/dev/trunk/source/CDTParser/src/de/uni_freiburg/informatik/ultimate/cdt/parser/CDTParser.java) and there in the method `parseAST(...)`.
There, we create a wrapper node around an `IASTTranslationUnit`. The first question will be: can we create just one translation unit from the whole program (i.e., from multiple input files), or do we have to find another approach?


## Verify real-world software 
Contact: [Daniel](https://github.com/danieldietsch)

As Ultimate matures, we are interested in gathering experience with the verification of real-world software written in C. To this end, we want to use existing tools (naturally, Ultimate among them) to verify properties of real-world software. 

The properties may range from rather simple common runtime errors (e.g., nullpointer dereferences, division by zero, etc.) over finding over/underflows to functional properties specified by annotations. 

Possible software sources are  
* Parts of [Trezor](https://trezor.io/), a hardware bitcoin wallet.
* [Newlib](https://sourceware.org/newlib/), an open-source math library  
* Closed-source examples
* Own proposals 

The project would involve selecting a suitable problem, trying to solve it with Ultimate and/or various other tools, and reporting the results. 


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
