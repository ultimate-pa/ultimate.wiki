## Delta Debugger for Model Checkers of C Programs
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/)

##### Motivation:
Consider a program P and a test input T such that there is an unexpected behavior of P applied to T. We want to find out the reason why this behavior has occurred.
Usually, the behavior is an error and we want to find the bug in the implementation which lead to that error.
A typical problem in practice is that the example might be very big, so the analysis is hard. A possible approach to simplify the example is called delta debugging.

##### Delta debugging:
Given an example and a set of simplification rules, a delta debugger applies the rules to the example as long as possible.
The output will be an example which
- is (locally) minimal with respect to the set of rules,
- still has the same behavior (i.e., the bug).

##### Task:
We have a Java framework with a lot of tools which work on C programs (e.g., for program verification) and already have a working implementation of a delta debugger for a different type of input (an automaton for our automata library).

- You implement the general architecture of a delta debugger for C programs in our Java framework. This means given a C program, minimize it with respect to a set of rules.
- Afterward, you develop and implement some possible rules to make it applicable.

In principle, you need not have any knowledge about the C programming language. You write the delta debugger in Java, while the C programs are only the input to your tool. For more sophisticated rules, you need to aquire some basic knowledge about C.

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


## Minimization of Büchi Nested Word Automata
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/) and [Matthias](https://github.com/Heizmann)

Extend ''2005 SIAMCOMP - Etessami, Wilke, Schuller - Fair Simulation Relations, Parity Games, and State Space Reduction for Buchi Automata'' to nested word automata.

## Minimization of Nested Word Automata by Reduction to (Max)SAT
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/) and [Matthias](https://github.com/Heizmann)

In this project we encoded the minimization problem for nested word automata (NWA) as a (propositional) logical formula. Any satisfying assignment corresponds to a quotienting of an equivalent NWA. A "minimal" NWA (with respect to this technique) can then be obtained from a satisfying assignment with a maximum number of ''true'' assignments.