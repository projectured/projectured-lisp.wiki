# String to Styled String Projection

This projection calculates the font, the font color, the fill color and the line color for the characters of the string by mapping them backward using the iomap.

## Printer
* string -> document
  * collect strings by iteratively going through the characters of the string
* string -> string
  * collect characters by iteratively going through the characters of the string having the same style 

## Reader
