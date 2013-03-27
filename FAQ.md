# Frequently Asked Questions

Please send your questions to mailto:projectured@gmail.com address.

## Why is ProjecturEd implemented in Common Lisp?
Because [Common Lisp](http://en.wikipedia.org/wiki/Common_Lisp) is a great programmable programming language.

## Does ProjecturEd support text navigation?
Yes, absolutely. A selection is a complex data structure that is a path into the document that is being edited. When the printer transforms the document, it also transforms the selections.

## What does it do when I hit delete at a syntax element?
You should rather ask yourself what should happen? What would be more productive for you?

## Can ProjecturEd represent invalid syntax?
Yes, it can. Operations can reference later documents in the projection, and applied there.