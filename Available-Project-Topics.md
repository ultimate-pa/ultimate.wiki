This is not a list of elaborated project/thesis proposals. It is rather a list of possible topics together with ideas how to realize them. 

For students of the University of Freiburg: Most of these topics can also result in a Bachelor Project, a Bachelor Thesis, a Master Laboratory, a Master Project, as well as a Master Thesis. If you are interested please contact us and we will discuss together how to adapt the topic accordingly.

## Automata Based Regression Verification
Contact: [Matthias](https://github.com/Heizmann)

Write interpolant automata to file. Use these interpolant automata for the verification of similar programs (e.g., the same program to which a patch was applied).

## CDT interface for Ultimate
Contact: Daniel and [Matthias](https://github.com/Heizmann)
We already have a preliminary version of an [Eclipse CDT](https://eclipse.org/cdt/) interface that works with old versions of Eclipse. Adapt our interface to recent version of Eclipse and improve it.

## Minimization of Büchi Nested Word Automata
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/) and [Matthias](https://github.com/Heizmann)

Extend ''2005 SIAMCOMP - Etessami, Wilke, Schuller - Fair Simulation Relations, Parity Games, and State Space Reduction for Buchi Automata'' to nested word automata.

## Follow-up: Implementation of Tree Automata
Contact: [Christian](http://swt.informatik.uni-freiburg.de/staff/christian_schilling/)

In a previous project we have laid the grounds for tree automata in our automata library.
In this project we want to implement standard algorithms such as intersection, difference, determinization, etc. for tree automata.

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

