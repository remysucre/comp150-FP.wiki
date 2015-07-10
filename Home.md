### Related Work
* [Seqaid](http://www.fremissant.net/proj/seqaid/seqaid.html#r2)
* [Leaky](http://www.fremissant.net/proj/leaky/leaky.html)
* [A Strict language pragma for GHC (ongoing)](http://www.googlemelange.com/gsoc/project/details/google/gsoc2015/adamse/5668600916475904)
* Colin Runciman, Lag and Drop.  Careful analysis of the space usage in lazy functional languages.
* Andre Voellmy (Paul Hudak's student from Yale) ICFP 2014? Haskell Symposium 2014?  Making GHC so a web server written in Haskell runs really fast.
* Predicting program properties from big code by Martin Vechev
* John Launchbury (consider in order by publication date)
  * Reversing Abstract Interpretations
  * Projections for Polymorphic Strictness Analysis
  * Implementing Projection Based Strictness Analysis
  * Bridging the Gulf
  * Unboxed values as first-class citizens
  * Semantics of lazy evaluation
  * Parametricity and unboxing with unpointed types
  * Lazy Functional State Threads  (State Monad done right in a lazy setting. State doesn't have to be strict)
  * Representing Demand by Partial Projections (on the edge)
  * Structuring DFS Algorithms (structuring lazy state; another on the edge)
  * Also look at citations of these papers: Wadler & Hughes original paper.
     * Wadler and Hughes, Projections for Strictness Analysis, FPCA LNCS 274, 1987.

### Strictness Analysis
Difficult to make it work in such a way that you could do whole-program analysis.  How many versions of program do you analyze?  How do you optimize across program boundaries?  Worker/wrapper introduces multiple entry-points into the function. 

### Questions/Approaches

* Collect a set of programs with strictness annotations
  * Build set of test inputs of increasing size
  * Measure performance of these programs with and without strictness annotations

* Collect a set of libraries with strictness annotations
  * Sources:
     * Mentioned in Real World Haskell
     * Mentioned in many downloaded programs.
  * Build test harnesses for these libraries.
  * Build set of test inputs of increasing size
  * Measure performance of these programs with and without strictness annotations

* Create a catalog of canonical examples of space-leaks
  * foldl
  * accumulating parameters

* Create a test harness for measuring (see Chapter 25, Real World Haskell)
  * running time
  * space usage

* Questions
   * How many strictness annotations appear in each program?
     * bang-patterns, strict fields, calls to seq, calls to rnf, irrefutable patterns, $! $!!
   * Are all the annotations necessary?  (Does the performance change if we remove some/all annotations?)
   * How big is the search space of strictness annotations?
   * How can we limit the size of this search space? 
     * Cap the number of annotations?
     * Leverage information from strictness analysis?
       * [GHC Demand Analysis](https://ghc.haskell.org/trac/ghc/wiki/Commentary/Compiler/Demand)
     * Only consider adding certain kinds of annotations?
     * Focus on portions of programs that are involved in hot spots?
   * How far can we get with brute force search?
   * Measure effectiveness of Diogenes' approach (genetic programming) on collected programs/examples
     * Can we be smarter about how genes are created?
   * Can we use MCMC-based search techniques ala Aiken's paper on super optimizers?
   * May want to have multiple versions of functions: how to decide how many and which one to use?
   * Separate first-order from higher-order cases?
   * Separate mono- and polymorphic cases?
 


* Keep all work in version control system

* Have all experiments output all relevant configuration information
   * date run
   * program
   * program inputs
   * program transformations (strictness annotations added, if any, etc)
   * total running time
   * memory usage over time
   * machine statistics and load