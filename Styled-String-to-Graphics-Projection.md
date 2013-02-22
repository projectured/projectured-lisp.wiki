# Styled String to Graphics Projection

This projection calculates the locations of graphics texts.

## Printer
* string -> text
  * location is calculated by summing up the sizes of previous strings in the document
  * text is the concatenation of the content of the strings having the same style
  * font is the font of the strings having the same style
  * font color is the font color of the strings having the same style
  * fill color is the fill color of the strings having the same style
* document -> canvas
  * location is 0,0
  * elements are collected by iteratively printing the elements of the document

## Reader
