### Usage
either condition true-block false-block

### Description
If condition is true, evaluates the first block, else evaluates the second.

either is a function!

### Arguments
condition -- [any-type!]  
true-block -- [block!]  
false-block -- [block!]  

### Examples
```
w> tested: true     
== true
w> either tested ["I'm tested"] ["I'm not tested"] 
== "I'm tested"
w> print either tested ["I'm tested"] ["I'm not tested"]
I'm tested
w> tested: not tested
== false
w> print either tested ["I'm tested"] ["I'm not tested"]
I'm not tested
```