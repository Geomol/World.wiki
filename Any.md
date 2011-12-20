### Usage
any block

### Description
Evaluates and returns at the first value that is not false or none.

any is a function!

### Arguments
block -- Block of expressions [block!]

### Examples
```
any [false false 1]
any [false true not-evaluated]
```
The function not-evaluated is not evaluated during processing of the any block.