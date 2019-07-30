# Large Block Encoding for Concurrent Programs

## Tasks
### 11. Use the developer GUI to analyze a program.
Examples in `trunk/examples/concurrent/`

Toolchain `trunk/examples/toolchains/PetriAutomizerBplInline.xml` or `trunk/examples/toolchains/PetriAutomizerCInline.xml`
### 12. Write Boogie programs
Write two new concurrent Boogie program (one safe/one unsafe) that are related to your thesis. 
### 13. Get familiar with AutomataScript and Petri nets
https://ultimate.informatik.uni-freiburg.de/?ui=int&tool=automata_library&task=automataScript&sample=151597609
Write two Petri nets that are related to your thesis. Demonstate somehow that large block encoding is speeding up automata operations
### 14. SV-COMP benchmarks
Get the pthread benchmarks from the SV-COMP https://sv-comp.sosy-lab.org/2019/
and verify one of these.

### 21. Inputs and Outputs of the algorithm
What are the inputs and outputs of the algorithm?
Are the several outputs?

### 22. Subroutines that the algorithm uses
What are subroutines provided by Ultimate are required?
Ultimate provides e.g., 
* computation of sp and wp (for each the input is a predicate and a code block, the output is a predicate)
* equivalence check for predicates
* transformation from CFG to Petri net
* computation of finite prefix of the unfolding of a 1-safe Petri net
* after the preceding computation: the relations inCausalRelation, inCoRelation, inConflict

## Literature
### Petri nets
[Petri nets on Wikipedia](https://en.wikipedia.org/wiki/Petri_net)

### Petri net unfoldings
1996TACAS - Esparza,Römer,Vogler - An Improvement of McMillan's Unfolding Algorithm

Textbook Unfoldings-Esparza-Heljanko

Semiar slides of Claus Schätzle

### Program Verification (in general) via Trace Abstraction
[Software Model Checking for People Who Love Automata](https://link.springer.com/chapter/10.1007/978-3-642-39799-8_2)

[Poster zu Ultimate Automizer](https://www2.informatik.uni-freiburg.de/~heizmann/2014SVCOMP-UltimateAutomizer-Poster.pdf)

### Program Verification for Concurrent Programs via Trace Abstraction
Bachelorarbeit of Julian Jarecki


