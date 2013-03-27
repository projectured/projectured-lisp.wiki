# Text Editor

The simplest text editor edits a sequence of characters similar to Notepad.

## Domain

The text editor uses the string domain for its document data structure, selections and operations.

A document example:

```common-lisp
(document ()
  "Hello World")
```

A selection example:

```common-lisp
(the sequence-position (pos 
  (the string (content-of 
    (the document document))) 
  3))
```

## Projection
The text editor uses a the following compound projection (simplified for understanding).
* sequential
  * string to styled string
  * styled string to graphics
