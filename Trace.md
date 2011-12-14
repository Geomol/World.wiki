### Usage
    trace mode

### Description
    Control evaluation tracing.
    trace is a function!

### Arguments
    mode -- [logic!]

### Examples
```rebol
w> trace on
   0 END_EXECUTE      0                                 
   0 END              0                                 
w> now
   0 LOAD_NONE        0                                 2               
   0 NOW              0                                 
   0 END_EXECUTE      0                                 
   0 END              0                                 
== 03-Dec-2011/10:13:55+1:00
```