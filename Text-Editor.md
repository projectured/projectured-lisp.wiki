# Text Editor

The text editor edits a styled sequence of characters similar to rich text editor.

## Domain

The text editor uses the styled string domain for its document data structure, selections and operations.

A document example:

```common-lisp
(document ()
  (TODO))
```

A selection example:

```common-lisp
(TODO)
```

## Projection
The text editor uses a the following compound projection (simplified for understanding).
* styled string to graphics
