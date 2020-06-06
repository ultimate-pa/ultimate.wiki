## Project Goal

Implement support for counting automata (CA) in Ultimate.
Motivation: We would like to have efficient powerset alphabets and words with fixed repetitions.

## Resources

### Preprint that contains a formal definition of counting automata and explains the determinization operation.
[2019APLAS - Holík,Lengál,Saarikivi,Turonová,Veanes,Vojnar - Succinct Determinisation of Counting Automata via Sphere Construction](https://arxiv.org/abs/1910.01996v1)

### Ultimate Installation
[Ultimate Installation](https://github.com/ultimate-pa/ultimate/wiki/Installation)

### Ultimate Web Interface
[Automata library in web interface](http://ultimate.informatik.uni-freiburg.de/automata_library)

## Ultimate

### Processing of Automata Script
1. AutomataScriptParser. Input: textual representation of .ats file, Output: Abstract syntax tree (AST)
2. AutomataScriptInterpreter. Input: AST, Construct automata in automata library data structures, use automata libarary to perform automata operations, Output: Status for each operation (success/failure), return value of print operation.

## Projekt Phases

### Projekt Planning
* Discuss the topic
* Read the paper (https://arxiv.org/abs/1910.01996v1) individually
* Work through the paper together for better understanding and to clarify misunderstandings

### Concept
* Consider Finite State Machines (FSM) and operations such as intersection, union, concatenation, reachability, ...
* Write down examples of FSM for every operation
* Consider if and how the algorithms for these operations can be modified to suit CAs
* Write down the modified/new algorithms for CAs in detail
* Write down examples of CA for every operation

### Implementation Preparation
* Install and configurate Ultimate
* Discuss data structures used in Ulatimate for FSM and their textual representation
* Write down basic idea for CA data structures
* Write down concept for textual representation
* Construct such a representation for the examples used for operations

### Implementation

## Current tasks

### Until 2020-06-08 (Discussion without Matthias)
* Write down CA data structures more detailed, maybe pseudocode
* Check if CA data structures are suitable for algorithms
* Write example in ATS (automata script) syntax und for formula [SMT-LIB](http://smtlib.org) notation. (e.g., `(and (>= c 0) (< c 20))`)

### Other
* (Matthias) Send links to data structure in Ultimate that are helpful to construct CA data structures
* Write down algorithms in more detail for our CA data structures (complicated!)
* Implement analogously to `AbstractNestedwordAutomatonAST` an AST data structure for counting automata.

## Overview of planned Implementation Tasks

### Automata script parser extension
Extend trunk/source/AutomataScriptParser/src/de/uni_freiburg/informatik/ultimate/plugins/source/automatascriptparser/AutomataTestFileGrammar.cup
This file defines the context-free grammar for which the parser is build and explains the parser how the AST is build.

### AST data structures for automata script files
* Implement a class analogously to `AbstractNestedwordAutomatonAST`
* This is NOT the automata library data structure for counting automata.
* No high-level data structures allowed!. Only Strings, Lists, Sets, Maps, Pairs, Relations, ...

### Counting automata data structure in automata library
Possibly useful classes in Ultimate: 
* `Term` for SMT-LIB formulas, 
* `AffineTerm` for integer terms if we want to have a more direct access to constants and counters, (conversion to and from `Term` already implemented)
* `PolynomialRelation` for binary integer relations, (conversion to and from `Term` already implemented)
* `AbstractRelation` our implementation for MAP<K, SET<V>> (abstract class, HashRelation is "default" implementation)
