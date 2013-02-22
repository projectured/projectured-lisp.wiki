# Tree Domain

This domain describes a simple hierarchic data structure. It allows nesting into it other arbitrary domains as content.

## Documents
* leaf
  * opening delimiter - a string
  * closing delimiter - a string
  * indentation - a number
  * content - any document
* node
  * opening delimiter - a string
  * closing delimiter - a string
  * separator - a string
  * indentation - a number
  * expanded - a boolean
  * children - a sequence of tree documents

## Selections
* tree document
* opening delimiter
* closing delimiter
* separator
* indentation

## Operations
* move up - replaces the selection to refer to the first character position of the opening delimiter of the parent node of the tree document context of the current selection
* move down - replaces the selection to refer to the first character position of the opening delimiter of the first child tree document of the tree document context of the current selection
* move left
* move right
* insert
  * target
  * content
* delete
  * target
* replace
  * target
  * content
* replace up
  * target
* wrap
  * target
* transpose left
  * target
* transpose right
  * target
* splice
  * target
* split
  * target
* merge
  * left target
  * right target
* collapse
  * target
* expand
  * target
* copy
* paste
