# Tree to String Projection

This projection may calculate the opening delimiter, the closing delimiter, the separator and the indentation of leaves and nodes by mapping them backward using the iomap.

## Printer
* leaf -> string
  * characters are the concatenation of the opening delimiter, the content and the closing delimiter of the leaf
* node -> string
  * characters are the concatenation of the opening delimiter, recursively printing the elements separated by the separator, and the closing delimiter of the node

## Reader
