## Error Invariants
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/) and [Matthias](https://github.com/Heizmann)

Motivation/Applications:
 - Analyzing an error trace helps a programmer understand the reason for an error.
 - Checking overapproximation in traces is relevant for an error.
 - Trace generalization (for test generation - avoids "similar" tests).

Relevant Literature:
2013 VMCAI - Christ, Ermis, Schäf, Wies - Flow-Sensitive Fault Localization

Problem:
Given a consistent (feasible) error trace in a program automaton, find statements that are irrelevant for feasibility of the trace.

General approach:
Analyze the "tiger" trace. Construct some trace formula for the tiger trace. Check satisfiability of this trace formula. Use interpolants or an unsatisfiable core to find the relevant conjuncts/statements.

Naive approach:
Construct the flow insensitive trace formula for the tiger trace; check satisfiability.

Two shortcomings of the naive approach:
 1. works only if tiger trace is infeasible (cases where error trace is feasible iff tiger trace is infeasible?)
 2. naive approach is not flow-sensitive

How to address these shortcomings:
 1. Do not analyze solely the tiger trace but analyze tiger trace + precondition, namely the weakest precondition wp(false, error-trace). Because not(wp(false, error-trace)) together with the tiger trace is infeasible.
 2. Use the flow-sensitive trace formula.

- Obstacle: Algorithm (from the paper) is only defined for traces that contain additional control flow information (if, endif, ...).
- Task: Develop a new algorithm for traces without control flow information (e.g., traces that orginate from program with gotos).

## Implementation of Tree Automata
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/)

In this project we implement tree automata in our automata library. For this we first need a data structure for trees and extend our parser appropriately. Then we need an automaton representation. Finally, we need an emptiness check as the first basic operation on tree automata.

## Minimization of Nested Word Automata by Reduction to (Max)SAT
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/) and [Matthias](https://github.com/Heizmann)

In this project we encode the minimization problem for nested word automata (NWA) as a (propositional) logical formula. Any satisfying assignment corresponds to a quotienting of an equivalent NWA. A "minimal" NWA (with respect to this technique) can then be obtained from a satisfying assignment with a maximum number of ''true'' assignments.

## Delta Debugger for Model Checkers of C Programs
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/)

Motivation:
A common problem for model checker developers is that if a bug occurs, this often happens while analyzing a big and complicated C program. It may then be hard to find the cause of the bug - at least it is very tedious and time-consuming.

Delta debugging is a technique to reduce the size of the C program while still preserving the bug.

In this project we develop a delta debugger for model checkers which reduces the size of a C program.

## Static Heap Separation through Pointer Analysis
Contact: [Alexander](http://swt.informatik.uni-freiburg.de/staff/nutz)

The memory model that is currently used by the C-to-Boogie-translation represents C's heap as one large Boogie array (to be precise one per Boogie type). This can cause inefficiency in various places in the verification. We want to apply pointer analysis to be able to split the heap representation into many arrays where we can always be sure which pointer accesses which array.