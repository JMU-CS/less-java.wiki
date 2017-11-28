Welcome to the less-java wiki!

TODO list:

* ready for competitive programming session
  * quick-and-easy deployment
  * problems
    * hello world
    * find largest number
    * oddgnome
    * 3n+1
  * bugs
    * fix function-local variable declarations (12/5)
    * fix variable scoping issue (12/5)

* all: testsuite
  * test harness for invalid programs
  * test harness to detect crashes and hangs
  * test harness for Java output
  * add more tests!
  * reformat output from JUnit
* feature: reimplement Decaf static analysis
  * duplicate symbols
  * return/break locations
  * expression types
  * function parameters
* feature: runtime exception handler
* design: data types (int, float, string)
* design: collections (list, set, map)


DONE:

* major feature: debug type inference
  * fix non-halting problem (11/28)
  * instantiate universal types at function calls (11/28)
* feature: scanner-based input (11/28)
* refactoring: `Program -> ( Func | Stmt | Test ) *` (10/24)
* major feature: unit tests (10/17)
  * test harness for compiled program output (10/17)
* feature: vim highlighting! (10/10)
* major feature: universal type inference (10/10)
* parser: let function names contain digits (9/26)
* parser: add comments (9/26)
  * add type annotations to all `type-inference.lj` functions (9/26)
* parser: fix operator precedence (9/19)
* codegen: print to stdout (9/19)