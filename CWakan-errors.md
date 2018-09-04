If the software detects an error within the program, either at runtime or during parsing, it will output a error massage of the form `Error: **** (Aborting processes)` and subsequently abort the process.
If you experience any other errors, like for example a segmentation fault, please report the error by creating a bug report in the issues section.

There are three groups of errors the software can recognize:
- Tokenization error: This error occurs in the tokenization phase and might mean that a string was opened but never closed.
- Parsing error: This means the program doesn't conform to the language's grammar. 
- Runtime error: This error occurs during execution of the program and always includes a slightly more specific description of the error. There are a couple types of runtime errors:
  * Type error: This means one of the inputs to the operation doesn't have the correct type.
  * Null error: This means that the input to a function is non existent. <br/>E.g. Trying to add with NOOP: ` 5 + ()`
  * Symmetry error: This means that a operation that requires the same amount of objects on tow or more inputs didn't receive the same amount of objects per input. <br/>E.g. `(2,3)+(4,4,6)`
  * Non-scalar condition error: This means one of your condition contains more than one object, which is not currently supported by the language.
  * Non-integer error: This means that a object, given as input to an operation requiring integers, wasn't an integer. This doesn't apply to list or string indexing since there indexes get rounded.
  * Unsupported *** error: This means that a certain feature is not currently implement.
  * Stack overflow: This means that the program reached the last 1% of the stack. This might be because of a function that calls itself forever. This error only exists on Linux since it uses <sys/resource.h>.