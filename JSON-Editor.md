# JSON Editor

The JSON editor edits a JSON document.

## Domain
The JSON editor uses the JSON domain for its document data structure, selections and operations.

A document example:

```common-lisp
(document ()
  (json/array
    (json/null)
    (json/boolean #f)
    (json/boolean #t)
    (json/number 42)
    (json/string "Hello World")
    (json/object
      ("foo" (json/number 43))
      ("bar" (json/string "Hello World"))
      ("baz" (json/array
               (json/number 44)
               (json/string "Welcome Home"))))))
```

A selection example:

```common-lisp
(the sequence-position (pos
  (the string (text-of
    (the json/string (elt
      (the list (elements-of
        (the json/array (content-of
          (the document document)))))
      4))))
  10))
```

## Projection
The JSON editor uses a the following compound projection (simplified for understanding):
* sequential
  * JSON to tree
  * tree to string
  * string to styled string
  * styled string to graphics