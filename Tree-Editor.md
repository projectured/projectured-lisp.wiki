# Tree Editor

The simplest tree editor edits a tree of strings.

## Domain
The tree editor uses the string domain nested into the tree domain for its document data structure, selections and operations.

## Projection
The tree editor uses a the following compound projection (simplified for understanding):
* sequential
  * tree to string
  * string to styled string
  * styled string to graphics