This page explains some of the notation and some definitions used in this wiki to describe the language.
* `P` denotes a string representing a program. `P` might, depending on the context it is used in, also refer to the program represented by the string P.
* `E` denotes an expression representing an operation. Like `P` it might also refer to the operation itself in some context. `E` might also be used with an index flowing it `E1` to clarify later explanations.
* `N` denotes a number token.
* `S` denotes a string token.
* `B` denotes a boolean token.
* `V` denotes a variable token.
* Every other character in a grammar rule will refer to a terminal and might therefore lose its mathematical meaning. <br/>E.g.: `E -> E * E` The star in this rule refers to a terminal and not to multiplication nor the kleene star.
* Rules will be set up based on tokens and not characters. Token will further be separated by spaces.
* The characters `α` and `ω` might be used to denote start and end of a file respectively.