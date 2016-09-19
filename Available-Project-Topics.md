This is not a list of elaborated project/thesis proposals. It is rather a list of possible topics together with ideas how to realize them. 

For students of the University of Freiburg: Most of these topics can also result in a Bachelor Project, a Bachelor Thesis, a Master Laboratory, a Master Project, as well as a Master Thesis. If you are interested please contact us and we will discuss together how to adapt the topic accordingly.


## Minimization of Büchi Nested Word Automata by Lookahead Simulation
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/)

The classical approach to Büchi automata minimization is by computing simulation relations. Such a relation is usually obtained by reduction to a two-player game. The most efficient approach for standard Büchi automata is lookahead simulation (published in the paper [Advanced Automata Minimization](http://arxiv.org/abs/1210.6624)) and there exists an [open-source implementation](http://www.languageinclusion.org/doku.php?id=tools).

In a previous project we have extended some simulation-based approaches (direct, delayed, and fair simulation) to Büchi nested word automata. In this project we want to extend lookahead simulation to Büchi nested word automata.

This is ideally a long-term project with both theoretical elaboration and a practical implementation in our automata library. For a short project we would either restrict ourselves to the theoretical part or a reimplementation of the classical algorithm.

## Automata Based Regression Verification
Contact: [Matthias](https://github.com/Heizmann)

Write interpolant automata to file. Use these interpolant automata for the verification of similar programs (e.g., the same program to which a patch was applied).

## CDT interface for Ultimate
Contact: [Daniel](https://github.com/danieldietsch) and [Matthias](https://github.com/Heizmann)

We already have a preliminary version of an [Eclipse CDT](https://eclipse.org/cdt/) interface that works with old versions of Eclipse. Adapt our interface to recent version of Eclipse and improve it.

## Implementation of Tree Automata Operations
Contact: [Alexander](http://swt.informatik.uni-freiburg.de/staff/nutz/)

In a previous project we have laid the grounds for tree automata in our automata library.
In this project we want to review standard algorithms such as intersection, difference, determinization, etc. for tree automata from the literature and implement them.
In particular, for efficiency reasons, we want to develop new on-the-fly algorithms which do not construct the whole automaton at once but only on demand.

## Use Modulo Arithmetic to Represent Machine Integer Operations
Contact:  [Matthias](https://github.com/Heizmann)

We have powerful tools for the logical reasoning over mathematical integers and hence we represent integer data types in computer programs by mathematical integers in our analyses.
However, using mathematical integers is unsound in general since primitive data types usually have a finite number of values. E.g., an `unsigned int` in C can take only values from 0 to 4294967295. Our analysis can be made sound by using one of the following transformations.

1. **The Falke Transformation**
We transform a C program over primitive data types into a program over mathematical integers. After each arithmetic operation we apply a modulo operation. E.g., if x is an unsigned int the expression `x + 1` is translated to `(x + 1) % 4294967296`.
2. **The Nutz Transformation**
We transform a C program over primitive data types into a program over mathematical integers. Before each comparison operation we apply a modulo operation. E.g., if x and y are unsigned ints, the expression `x == y` is  translated to `(x % 4294967296) == (y % 4294967296)`.
Check the following examples for more details [NutzTransformation01.c](https://github.com/ultimate-pa/ultimate/blob/dev/trunk/examples/programs/regression/c/NutzTransformation01.c) 
[NutzTransformation02.c](https://github.com/ultimate-pa/ultimate/blob/dev/trunk/examples/programs/regression/c/NutzTransformation02.c) 
[NutzTransformation03.c](https://github.com/ultimate-pa/ultimate/blob/dev/trunk/examples/programs/regression/c/NutzTransformation03.c) 
[NutzTransformation04.c](https://github.com/ultimate-pa/ultimate/blob/dev/trunk/examples/programs/regression/c/NutzTransformation04.c) 
[NutzTransformation05.c](https://github.com/ultimate-pa/ultimate/blob/dev/trunk/examples/programs/regression/c/NutzTransformation05.c) 

The latter transformation is already implemented. Task: implement the first transformation and evaluate both.

## A Sound but Efficient Extension of the Hoenicke-Lindenmann Memory Model
Contact:  [Matthias](https://github.com/Heizmann)
### Motivation
Our x86 computers store data bytewise. E.g., if a program writes the unsigned 
int 259 at the address ADDR, the computer will store only the least significant 
eight bit (here 3 in decimal representation) at ADDR and the next eight bit 
(here 1 in decimal representation) will be stored at ADDR+1.

In a naive model for the memory of the computer we read and store date 
bytewise. This is very costly, especially if we use integers to represent 
data. If the program writes the value of an unsigned int variable x at address 
ADDR we have to use modulo and division operations to get the value of each 
byte and we store x%256 at ADDR, we store (x/256)%256 at ADDR+1, ...

The Hoenicke-Lindenmann memory model circumvents this problem. Here, the 
memory is modeled as an array whose indices are addresses and whose values are 
integers. If the program writes the value of x to ADDR we just store its value 
at this address in our array. This is unsound, e.g., in the case were we read 
data from ADDR+1 (because we stored nothing here).
See [HoenickeLindenmannConcessions01.c](https://github.com/ultimate-pa/ultimate/blob/e1d141bef1746c16d17de51d66ec50e874e45419/trunk/examples/programs/toy/HoenickeLindenmannConcessions01.c)
for an example

### Basic Idea
Do not store only the integer values in a data array. Use additionally an 
OrigAddress array and a TypeSize array. The indices of both arrays are 
addresses. The values of OrigAddress are non-positive integers, the values of 
TypeSize are positive integers.
In the OrigAddress array we store how far the real data is displaced. E.g., if 
we store an int (bytesize four) at ADDR, we also store

    OrigAddress[ADDR]:=0
    OrigAddress[ADDR+1]:=-1
    OrigAddress[ADDR+2]:=-2
    OrigAddress[ADDR+3]:=-3
In the TypeSize array we store how many memory cells would be occupied by the
naive memory model. E.g., if we store an int (bytesize four) at ADDR, we also 
store

    TypeSize[ADDR]:=4
These three arrays will allow us to compute the exact data for each address in 
a way that does not require composition/decomposition to bytes in most cases.

### Optimization
Take care that the control flow graph has two parallel edges for reading data.
One for the simple case `(OrigAddress[ADDR]==0)` and one for the case where we 
have to compose bytes.

Take care that the control flow graph has two parallel edges for storing data.
One for the simple case `(OrigAddress[ADDR]==0 || size >=TypeSize[ADDR] )` and 
one for the case where we have to decompose into bytes.

Nice feature of traces that contain at least one simple-case-edge:
Will be infeasible in most cases.

Nice feature of traces that contain only simple-case-edges:
Additional arrays will be irrelevant in most cases and hence not occur in 
proofs.

In case the decomposition of integers to bytes would be too costly we could 
overapproximate data operations in the non-simple case edges. We would loose 
precision but we would still be sound.

### Obstacles
We have to initialize the OrigAddress array with zeros. We can do this using 
the following assume statement at the beginning of the program.

    forall i OrigAddress[i]==0
However, quantifiers are very expensive!

We have much more array operations than before.

## Verification of Portable C Code
Contact:  [Matthias](https://github.com/Heizmann)

Once, we had a C2Boogie translation that was independent of type sizes (e.g., 
sizeof(long) is not fixed to 4 bytes).
We discontinued the support for this setting for good reasons:
1. Unsound in the SV-COMP
2. Introduces nonlinear arithmetic
3. ... ?

Once, our plan was to check use exactly the semantics of the C standard, and 
not the semantics of common compilers/architectures (e.g., if some operation 
is implementation defined we should just havoc the resulting variable)
We discontinued the support for this for good reasons:
A lot of nondeterminism is expensive.


It seems to me that other tool try to become more implementation specific.

Let us don't play (only) where the elephants dance.

Furthermore, other tools might not check portable code, because they have 
problems that we don't have.
- We can deal with nonlinear arithmetic.
- Our C2Boogie translation is quite flexible.
- Our model checker can deal with a lot of nondeterminism.

I think we can write a nice paper in which we explain how ultimate finds bug in 
code that should strictly follow the C standard and that was meant to be 
portable.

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
