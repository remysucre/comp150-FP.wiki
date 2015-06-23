Welcome to the comp150-FP wiki!

### Related Work
[Seqaid](http://www.fremissant.net/proj/seqaid/seqaid.html#r2)
[Leaky](http://www.fremissant.net/proj/leaky/leaky.html)
strictness pragma (ongoing) google summer of code

### Questions/Approaches

* Collect a set of programs with strictness annotations
  * Measure performance of these programs with and without strictness annotations

* Collect a set of libraries with strictness annotations
  * Consider building test harnesses for these libraries.

* Create a catalog of canonical examples of space-leaks

* Questions to answer
   * How many strictness annotations appear in each program?
     * bang-patterns, strict fields, calls to seq, calls to rnf, irrefutable patterns
   * Are all the annotations necessary?  (Does the performance change if we remove some/all annotations?)
   * How big is the search space of strictness annotations?
     * How can we limit the size of this search space? 

