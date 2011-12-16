### Usage
probe value

### Description
Prints a molded value and returns that same value.

probe is a function!

### Arguments
value -- [any-type!]

### Examples
```
w> probe pi
3.141592653589793
== 3.141592653589793
w> probe a
** Script error: a has no value
** Near: probe a
w> a: [1 2 3]
== [1 2 3]
w> probe a
[1 2 3]
== [1 2 3]
```

### Related
* [Mold](https://github.com/Geomol/World/wiki/Mold)
* [??](https://github.com/Geomol/World/wiki/printvar)
