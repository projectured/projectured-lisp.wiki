Most of the following screenshots were taken using the SDL backend.

Demo
----
This is a literate programming example that shows many different domains mixed.

![Graphics](http://img441.imageshack.us/img441/431/tkv.png)

How to write tests
------------------

This example shows how could one mix tests and code in literate programming.

![Graphics](http://s29.postimg.org/uu0g6ny1z/Screenshot_from_2014_02_15_12_20_16.png)

Graphics
--------

The graphics domain supports the usual graphical primitives such as point, line, rectangle, circle, polygon, text, image, etc.

![Graphics](http://s4.postimage.org/gxkbkerbx/graphics.png)

JSON
----

The JSON domain supports the well-known JSON data types: null, true, false, numbers, strings, arrays and objects. Notice how the editor knows what is under the mouse. Also remember that the underlying data structure is not text even if it seems to be so.

![JSON](http://s7.postimage.org/h68frkygr/json.png)

XML
---

The XML domain supports elements, attributes and text. Syntax highlight and automatic indentation is based on the domain specific document data structure.

![XML](http://s7.postimage.org/it6u4apa3/xml.png)

Book
----

The book domain supports books, chapters nested into each other, paragraphs, ordered lists, etc. along with automatic word wrapping.

![Book](http://s7.postimage.org/8dmvq5ny3/book.png)

Java
----

The Java domain supports only a limited set of Java code. These include among others: method declarations, method arguments, qualifiers, types, expressions, function applications, constants, etc. Syntax highlight is based on the input document data structure instead of the parser.

![Java](http://s15.postimage.org/iy6qger1n/java.png)

Common Lisp
-----------

The Common Lisp domain supports only a limited set of Common Lisp code. These include among others: function definitions, function arguments, a few special forms, function applications, constants, etc. Syntax highlight is based on the input document data structure instead of the parser.

![Walked Lisp Form](http://s18.postimage.org/shrhueh0p/walked_lisp_form.png)

Object
------

This example demonstrates a generic projection that can convert any object into a table. In fact the object shown is part of the document shown in the XML example.

![Table](http://s18.postimage.org/o7ctytbxl/table.png)

Nesting
-------

This example document shows a mixed document data structure. The document contains Common Lisp code mixed with JSON and XML simultaneously. Syntax highlight, automatic indentation and other features play nicely together. Notice how the editor still knows what is what when the tooltip pops up at the mouse.
![Nested](http://s16.postimage.org/kg2dxcpqd/nested.png)

Mixed Table
-----------

This example demonstrates how different domains can be put together in the same table.

![Complex](http://s13.postimage.org/fj2jttkhz/complex.png)

Mixed Book
----------

This is the most complex document and projection example. It shows how you could mix all the previously mentioned domains into a single book with chapters, tables, code, etc. Note that the editor still provides automatic indentation, syntax highlight, automatic separators and delimiters, etc. Editing any part of that document should still be possible with highly context sensitive editing operations. This gives a new meaning to literate programming.

![WOW](http://s15.postimage.org/fl337fmuj/wow.png)

SLIME
-----

This example shows how the SLIME backend displays the output of the mixed domain example.

![SLIME](http://s13.postimage.org/quapyoemf/slime.png)

WEB
---

This example shows how the WEB backend displays the JSON example in the Chromium web browser using JavaScript.

![WEB](http://s8.postimage.org/sjudkp3ed/web.png)