# JSON to Tree Projection

## Printer
* null -> leaf
  * no delimiters
  * content is "null"
* boolean -> leaf
  * no delimiters
  * content is "true" or "false"
* number -> leaf
  * no delimiters
  * content is the string representation of the number
* string -> leaf
  * delimiters are "
  * content is the string
* array -> node
  * opening delimiter is [
  * closing delimiter is ]
  * separator is ,
  * children are collected by recursively printing the elements of the array
* object -> node
  * opening delimiter is {
  * closing delimiter is }
  * separator is ,
  * children are collected by recursively printing the entries of the object
* object entry -> node
  * no delimiters
  * separator is :
  * children are collected by adding a leaf for the key of the entry and recursively printing the value of the entry
* object entry key -> leaf
  * delimiters are "
  * content is the key

## Reader
