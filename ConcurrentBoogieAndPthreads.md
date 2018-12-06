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
Note that analogously to the Boogie specification we use `Id^{,+}` to denote a comma-separated list of identifiers.

Syntax: `fork Expr^{,+} Id ( Expr* );`

Semantics: Creates a new thread that runs the ``Id`` procedure. <br />
First argument: non-empty list of thread identifier, <br />
Second argument: name of the called procedure, <br />
Other arguments: arguments of the called procedure.


### Join Statement
Syntax: ` join Expr^{,+} assign Expr^{,+};`

We call the first list of expressions the _thread identifiers argument_ and we call the second list of expressions the  _assigned variables argument_.

Semantics: Joins the control-flow of the current thread and another thread.
We try to join a thread whose thread identifiers coincide with the values of the thread identifiers argument.
...matching return values...
The Join statement waits until such a thread has terminated.
If a thread has been joined the control-flow of the current thread continues.
...
Waits for the thread with the identifier `Expr^{,+}` to terminate. If the thread has already terminated, then it returns immediately.<br />
If the thread returns no value, the `assign Expr^{,+}` part can be omitted. Otherwise the return value will be written to the `Expr^{,+}`. Note that the number of return values must fit the numbers of expression given.<br />
First argument: non-empty list of thread identifier, <br />
Second argument: non-empty list of expressions.

## C-to-Boogie support
### pthread_create to fork

C-Syntax: `pthread_create(pthread_t *tid, const pthread_attr_t *attr, void *(*foo) (void *), void *x);`

We translate the given `pthread_create` statement from C into the following boogie statement:

`fork tid foo(x);`

Semantics: Here, `tid` becomes an integer variable to identify the created thread and `x` points to a location in the memory. Currently we ignore the second argument `*attr` of `pthread_create`.

### pthread_join to join

C-Syntax: `pthread_join(pthread_t tid, void **retval);`

We translate the given `pthread_join` statement from C into the following boogie statement:

`join tid assign retval;`

Semantics: Here, `tid` becomes an integer variable and `retval` is a pointer. If the second argument of `pthread_join` is NULL or 0, we translate the statement just into `join tid;`

## Boogie-to-CFG support
### Fork Statement

Let P be the name of the forked procedure.<br />
For each forked procedure we add two global variables:
1. `thidvar_P` - stores the identifier or list of identifiers for the created thread
2. `th_P_inUse` - stores the information if procedure P is currently forked or not

and three edges to the CFG:
1. One that points to the next location of the current procedure. It is labeled with `fork thidvar_P`.
2. Another that points to the entry location of the forked procedure. This edge is labeled with the actual fork statement (here `fork x foo(y, z)`). It also assigns the global variables `thidvar_P` and `th_P_inUse`.
3. and finally the edge pointing to an exception that is raised when the procedure P is already forked.

### Example:

[[img/concurrency/fork_description.png]]


### Join Statement

Let P be the name of the forked procedure.<br />
For each join statement we add one edge from each exit location of a potential forked procedure.<br />
A potential procedure has the same number and types of expressions in the ``thidvar_P`` variable as the given arguments in the join statement.<br />

### Example:

[[img/concurrency/join_description.png]]

## Tasks
### Boogie examples

Implement algorithms that solve the [mutual exclusion problem](https://en.wikipedia.org/wiki/Mutual_exclusion) and implement them in our (extended) Boogie language. Take e.g., the algorithms that have already been implemented in our [webinterface](https://monteverdi.informatik.uni-freiburg.de/tomcat/Website/?ui=int&tool=concurrent_trace_abstraction). We will use these examples as regression tests.