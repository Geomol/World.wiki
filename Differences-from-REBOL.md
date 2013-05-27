##append

Returns the current position of the series. In REBOL, the head is returned.

##bind

In World, blocks and functions are bound to contexts. In REBOL, words are bound.

##context!

This is the name of objects in REBOL.

##copy

Copying is deep by default in World. Use copy/shallow to get the default behaviour in REBOL.

##empty?

Checks the whole series from head, if it's empty.

##insert

Returns the current position of the series. In REBOL, the position after the insert is returned.

## make

Always take two arguments.

##object!

Objects are called contexts in World.

##query

Returns a context, like query does in R3. Query works differently in R2.

## set

Does not have the /any refinement, as any value an be set by default, also of type unset! And set sets a word at the parent context in World, where it's the local context in REBOL. Use set/local to do this in World.

## KWATZ!

World can load nearly anything, enabling block parsing of nearly any dataset.