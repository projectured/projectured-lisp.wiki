# JSON Editor

The JSON editor edits a JSON document.

## Domain
The JSON editor uses the JSON domain for its document data structure, selections and operations.

## Projection
The JSON editor uses a the following compound projection (simplified for understanding):
* sequential
  * JSON to tree
  * tree to string
  * string to styled string
  * styled string to graphics