Welcome to the less-java wiki!

TODO list:

* all: testsuite
  * test harness for invalid programs (10/3)
  * test harness to detect crashes and hangs (10/3)
  * test harness for Java output
  * test harness for compiled program output
* analysis: work on universal type inference
  * fix non-halting problem (10/3)
  * instantiate universal types at function calls (10/3)
* analysis: reimplement Decaf features
  * duplicate symbols
  * return/break locations
  * expression types
  * function parameters
* feature: scanner-based input
* feature: runtime exception handler
* feature: vim highlighting! :)

DONE:

* parser: let function names contain digits (9/26)
* **parser: add comments (9/26)**
  * add type annotations to all `type-inference.lj` functions (9/26)
* parser: fix operator precedence (9/19)
* codegen: print to stdout (9/19)