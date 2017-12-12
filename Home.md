Welcome to the less-java wiki!

TODO list:

* fix variable scoping issue (1/8)
* feature: native data types (1/8)
  * int (Integer)
  * bool (Boolean)
  * real (Double)
  * string (String)
* feature: collections (1/8)
  * list '[]' (ArrayDeque): enqueue/dequeue, push/pop, insert/remove/get/set, size
  * set '{}' (HashSet): add/remove/contains, (union/intersection/difference?), size
  * map '<>' (HashMap): put/get/remove, getKeys/containsKey, size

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
  * report line numbers
* feature: runtime exception handler


DONE:

* design: collections (12/12)
* ready for competitive programming session (12/8)
  * quick-and-easy deployment
  * problems
    * hello world
    * find largest number
    * oddgnome
    * 3n+1
* fix function-local variable declarations (12/5)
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