# Graphics Domain

This domain describes the graphics drawing data structures. If the editor has a graphics display output device, then the printer produces output in the data structures of this domain.

## Documents
 * point
   * location - a 2d number
   * stroke color - an ARGB color
 * line
   * begin location - a 2d number
   * end location - a 2d number
   * stroke color - an ARGB color
 * rectangle
   * location - a 2d number
   * size - a 2d number
   * stroke color - an ARGB color
   * fill color - an ARGB color
 * polygon
   * points - a sequence of 2d numbers
   * stroke color - an ARGB color
   * fill color - an ARGB color
 * circle
   * location - a 2d number
   * radius - a number
   * stroke color - an ARGB color
   * fill color - an ARGB color
 * ellipse
   * location - a 2d number
   * radius - a 2d number
   * stroke color - an ARGB color
   * fill color - an ARGB color
 * text
   * location - a 2d number
   * text - a string
   * font - a filename and size
   * font color - an ARGB color
   * fill color - an ARGB color
 * image
   * location - a 2d number
   * source - a filename
   * size - a 2d number
 * canvas
   * location - a 2d number
   * elements - a sequence of graphics documents
 * viewport
   * location - a 2d number
   * size - a 2d number
   * content - any graphics document

## Selections
 * graphics document

## Operations
 * insert
 * delete
 * translate
 * scale
 * rotate
 * change stroke color
 * change fill color
 * change font color
