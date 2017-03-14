## Minimization of Büchi Nested Word Automata by Lookahead Simulation
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/)

The classical approach to Büchi automata minimization is by computing simulation relations. Such a relation is usually obtained by reduction to a two-player game. The most efficient approach for standard Büchi automata is lookahead simulation (published in the paper [Advanced Automata Minimization](http://arxiv.org/abs/1210.6624)) and there exists an [open-source implementation](http://www.languageinclusion.org/doku.php?id=tools).

In a previous project we have extended some simulation-based approaches (direct, delayed, and fair simulation) to Büchi nested word automata. In this project we want to extend lookahead simulation to Büchi nested word automata.

This is ideally a long-term project with both theoretical elaboration and a practical implementation in our automata library. For a short project we would either restrict ourselves to the theoretical part or a reimplementation of the classical algorithm.


## Implementation of Hybrid Automata Support
Contact: [Marius](https://github.com/greitsch)

Hybrid automata are a way to model real-world cyber-physical systems. A hybrid automaton is essentially a non-deterministic automaton, where - in addition - the locations contain invariants over the automaton's variables and some description of the change of the dynamic variables in form of a differential equation. This way, a hybrid automaton is allowed to stay in some location, instead of taking an enabled transition immediately, as long as the invariant of such location is not violated. Its variables are changed according to the specified dynamics as long as it stays in said location.

A network of hybrid automata contains multiple hybrid automata that share some variables. A run of such a network of hybrid automata considers all contained hybrid automata in parallel.

A well-known model checker for networks of hybrid systems is [SpaceEx](http://spaceex.imag.fr) which is specialized for the computation of differential equations. It performs a reachability analysis of the state space of the network and checks for safety properties. SpaceEx' input is an [XML file](http://spaceex.imag.fr/documentation/user-documentation/spaceex-modeling-language-33) that contains a description of the hybrid automaton network.

The task of this project is to use the already existing SpaceEx XML parser and to implement the construction of the parallel product of all hybrid automata contained in a network of hybrid automata. Furthermore, this "flattened" SpaceEx model should then be translated into a Boogie program, thus enabling Ultimate's analysis plugins, such as Automizer or Abstract Interpretation, to perform some analyses on the result.

The goal of this project is to end up with a translation of hybrid automata to Boogie code which in turn can be used to check some properties on. Furthermore, when a property has been checked on the Boogie code, we would like to reason about the original hybrid system. Finally, we would like to compare accuracies, run times, pitfalls, etc. of the Boogie translation and Ultimate analysis process to SpaceEx' analysis to find out where either tool can be improved to provide more precise results.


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

## Fault Localization
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/) and [Matthias](https://github.com/Heizmann)

##### Motivation/Applications:
 - Analyzing an error trace helps a programmer understand the reason for an error.
 - Checking overapproximation in traces is relevant for an error.
 - Trace generalization (for test generation - avoids "similar" tests).

##### Relevant Literature:
2013 VMCAI - Christ, Ermis, Schäf, Wies - Flow-Sensitive Fault Localization

##### Problem:
Given a consistent (feasible) error trace in a program automaton, find statements that are irrelevant for feasibility of the trace.

###### General approach:
Analyze the "tiger" trace. Construct some trace formula for the tiger trace. Check satisfiability of this trace formula. Use interpolants or an unsatisfiable core to find the relevant conjuncts/statements.

###### Naive approach:
Construct the flow insensitive trace formula for the tiger trace; check satisfiability.

Two shortcomings of the naive approach:
 1. works only if tiger trace is infeasible (cases where error trace is feasible iff tiger trace is infeasible?)
 2. naive approach is not flow-sensitive

How to address these shortcomings:
 1. Do not analyze solely the tiger trace but analyze tiger trace + precondition, namely the weakest precondition wp(false, error-trace). Because not(wp(false, error-trace)) together with the tiger trace is infeasible.
 2. Use the flow-sensitive trace formula.

- Obstacle: Algorithm (from the paper) is only defined for traces that contain additional control flow information (if, endif, ...).
- Task: Develop a new algorithm for traces without control flow information (e.g., traces that orginate from program with gotos).

## Static Heap Separation through Pointer Analysis
Contact: [Alexander](http://swt.informatik.uni-freiburg.de/staff/nutz)

The memory model that is currently used by the C-to-Boogie-translation represents C's heap as one large Boogie array (to be precise one per Boogie type). This can cause inefficiency in various places in the verification. We want to apply pointer analysis to be able to split the heap representation into many arrays where we can always be sure which pointer accesses which array.

## Data flow graphs for parallel programs
Contact:  [Alex](https://github.com/alexandernutz)

Say we have a way of proving correctness of a program (+ property) given its data flow graph (DFG) which we call data flow proofs.

Given: a parallel program (+ property) P as a set of control flow graphs (one per thread)

Which ways to define the DFG of P are there? What is their effect on the proving power of the data flow proofs?

A trivial way that would retain full proving power is to take the DFG of the interleaving semantics (parallel product) of P (i.e. the CFG that represents all interleavings of the single threads' executions). However the parallel product's size is exponential in the number of threads. Is there a way to avoid this blow-up (at least in some cases)?
