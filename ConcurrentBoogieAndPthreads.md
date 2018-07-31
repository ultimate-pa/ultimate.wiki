# Concurrent Boogie and Pthreads

## Introductory Material

### Boogie
* Boogie specification (noch kein Support für Nebenläufigkeit)[This is Boogie 2](http://research.microsoft.com/en-us/um/people/leino/papers/krml178.pdf)
* Microsoft's tool for Boogie verification[Boogie @ rise4fun](http://rise4fun.com/Boogie)
* A Boogie interpreter [Boogaloo](http://comcom.csail.mit.edu/comcom/#Boogaloo)
* Some extension of Boogie for concurrency (maybe not what we want)[CIVL](http://research.microsoft.com/apps/pubs?id=238907) 

### Ultimate
* [Web interface of Ultimate Automizer](https://ultimate.informatik.uni-freiburg.de/automizer/)
* [Installation instructions](https://github.com/ultimate-pa/ultimate/wiki/Installation)
* [Our workaround for verification of concurrent programs](https://ultimate.informatik.uni-freiburg.de/?ui=int&tool=concurrent_trace_abstraction)
* [Our Boogie extensions](https://github.com/ultimate-pa/ultimate/wiki/Boogie)

### Pthreads
[Pthreads in Wikipedia](https://en.wikipedia.org/wiki/POSIX_Threads)

Example programs that we would like to handle are in the pthreads* subfolders of the [SV-COMP C benchmarks](https://github.com/sosy-lab/sv-benchmarks/tree/master/c)


## Project Goals
- Erweitere Boogie in Ultimate um Support für Nebenläufigkeit.
    + Erweitere unseren Boogie AST um neue Sprachkonstrukte.
    + Erweitere unseren Boogie Parser.
    + Erweitere unsere Boogie-zu-Boogie Transformationen um Support für neue Sprachkonstrukte.
- Erweitere unsere Boogie-zu-Kontrollflußgraph um Support  für neue Sprachkonstrukte.
- Erweitere unsere C-zu-Boogie Übersetzung um Support für pthread.
- Create a document or wikipage that documents our extension

## First Idea for a Boogie Extension
Add two new statements
### Fork Statement
Syntax: `` fork Expr Id ( Expr* ) ``

Semantics: Call procedure ``Id`` as a new thread. First argument: thread identifier, Second argument: name of called procedure, Other arguments: arguments of called procedure

Note that analogously to the Boogie specification we use `Id^{,+}` to denote a comma-separated list of identifiers.

### Join Statement
Syntax: ` join Expr `

` join Id^{,+} := Expr `

Semantics: Wait until thread with thread identifier `Expr` has been finished. 

## Boogie-to-CFG support
### Fork Statement

For each fork statement we add two global variables:
1. `th_id_X` - stores the identifier for the Xth thread created. Where X is the number of created thread.
2. `th_X_inUse` - stores the information if thread X is currently in use or already joined.

and three edges to the CFG:
1. One that points to the next location of the current procedure. It is labeled with `fork th_id_X`.
2. Another that points to the entry location of the forked procedure. This edge is labeled with the actual fork statement (here `fork x foo(y, z)`). It also assigns the global variables `th_id_X` and `th_X_inUse`.
3. and finally the edge pointing to an exception that is raised when the thread is already in use.

## Tasks
### Boogie examples

Implement algorithms that solve the [mutual exclusion problem](https://en.wikipedia.org/wiki/Mutual_exclusion) and implement them in our (extended) Boogie language. Take e.g., the algorithms that have already been implemented in our [webinterface](https://monteverdi.informatik.uni-freiburg.de/tomcat/Website/?ui=int&tool=concurrent_trace_abstraction). We will use these examples as regression tests.