# Tree Editor

The simplest tree editor edits a tree of strings.

## Domain
The tree editor uses the string domain nested into the tree domain for its document data structure, selections and operations.

A document example:

```common-lisp
(document ()
  (tree/node ()
    (tree/leaf ()
      "first")
    (tree/node ()
      (tree/leaf ()
        "second")
      (tree/leaf ()
        "third"))
    (tree/leaf ()
      "fourth")))
```

A selection example:

```common-lisp
(the sequence-position (pos
  (the string (content-of
    (the tree/leaf (elt
      (the list (children-of
        (the tree/node (content-of
          (the document document)))))
      0))))
  1)))
```

## Projection
The tree editor uses a the following compound projection (simplified for understanding):
* sequential
  * tree to string
  * string to styled string
  * styled string to graphics