# Overview

Ultimate is able to verify programs, which are using floating point data types. This is realized with the [Floating Point SMT Theory](http://smtlib.cs.uiowa.edu/theories-FloatingPoint.shtml).

The functions, types and constants are mapped to the appropriate SMT Functions using the "builtin" keyword in the Boogie translation. It works only if the Bitvectortranslation is used.


# Usage

Some ultimate settings are needed to work with floating types:

* Automizer (Trace Abstraction)
  * [x] use separate solver for trace checks
  * Logic for external solver: `QF_BVFP`
* C+ACSL to Boogie Translator
  * [x] use bitvectors instead of ints
* RCFGBuilder
  * Logic for external solver: `QF_BVFP`