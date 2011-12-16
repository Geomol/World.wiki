### Usage:
?? 'name

### Description:
Prints a variable name followed by its molded value. (debugging)

?? is a function!

### Arguments:
name -- [any-type!]

### Examples
```
w> ?? pi
pi: 3.141592653589793
== 3.141592653589793
w> ?? source
source: func [
    "Prints the source code for a word." 
    'word [word!]
][
    prin word 
    print either value? word [
        [":" mold get word]
    ] [
        " undefined"
    ] 
    exit
]
```

### Related
* [Help](https://github.com/Geomol/World/wiki/Help)
* [Mold](https://github.com/Geomol/World/wiki/Mold)
* [Probe](https://github.com/Geomol/World/wiki/Probe)
