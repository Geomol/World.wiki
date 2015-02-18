In World, datatypes are equal to words with the default datatype spelling.

w> equal? integer! 'integer!
== true

This makes it possible to have SWITCH statements like:

w> switch type? 1 [integer! [print "it's an integer!"]]
it's an integer!

In Rebol, you would need to either reduce the block or use TYPE?/WORD.