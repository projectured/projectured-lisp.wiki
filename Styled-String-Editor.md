# Styled String Editor

The styled string editor edits a styled sequence of characters similar to rich text editor.

## Domain

The styled string editor uses the styled string domain for its document data structure, selections and operations.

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
The styled string editor uses a the following compound projection (simplified for understanding).
* styled string to graphics