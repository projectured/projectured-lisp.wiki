# Features

## All Domains
* mixing different domains
  * Nesting different domains into each other allows creating documents that better capture the user's intention.
* sorting
  * Changing the order of some elements in the document makes navigation and understanding easier.
* filtering
  * Removing unimportant parts of the document and editing only some other parts that match the filter criteria makes focusing easier.
* multiple different notations
  * Editing the same data structure in multiple different notations optionally simultaneously makes understanding and reviewing the content easier.

## Text Domain
* text style
  * Changing the fonts, colors and other text properties in arbitrary domains allows highlighting important parts.
* search and replace
* inline other domains

## Graphics Domain
* graphics style
* inline other domains

## Data Structure Domains
* notable examples are JSON, XML, etc.
* syntax highlighting
  * Automatic and proper syntax highlighting (e.g. fonts, colors) differentiates between all kinds of document constructs. This is easily provided by following the printer projection from the edited data structure towards the text domain and applying the selected syntax highlight rules.
* indentation
  * Automatic and proper indentation differentiates between all kinds of document constructs similarly to syntax highlighting and applies indentation rules based on the context.
* free renaming
  * Renaming any definition is as simple as typing anywhere where the name appears. All other occurrences of the same name will automatically reflect changes during editing because they are effectively the same part of the edited data structure.

## Programming Language Domains
* notable examples are Common Lisp, Java, etc.
* literate programming
  * Mixing arbitrary domains with programming languages and using multiple different notations along with filtering and sorting gives a new meaning to the term.
* syntax highlighting
  * Automatic and proper syntax highlighting (e.g. fonts, colors) doesn't only work for keywords, but it also differentiates between literals, variables, arguments, function definitions, function calls, class definitions, statements, special forms and all kinds of language constructs. This is easily provided by following the printer projection from the edited data structure towards the text domain and applying the selected syntax highlight rules.
* indentation
  * Automatic and proper indentation differentiates between all kinds of language constructs similarly to syntax highlighting and applies indentation rules based on the context.
* free renaming
  * Renaming a local variable, an argument, a function, a class or any other definition is as simple as typing anywhere where the name appears. All other occurrences of the same name will automatically reflect changes during editing because they are effectively the same part of the edited data structure.
* multiple names
  * Supporting assigning multiple names to any definition and using any one of them based on arbitrary user preferences is easily achieved by selectively projecting names towards the text domain.
* word wrapping
  * Inline documentation, banner comments, line ending comments and any code construct supports automatic word wrapping to avoid flowing out of the visible area.
* styled documentation
  * Inline documentation and comments may have arbitrary text styles (e.g. fonts, colors), may contain graphics, tables, bulleted lists, and other constructs to help understanding the code.
* line numbering
* mathematical notation
  * Inline numeric expressions may use the well-known mathematical notations (division, square root, power, integral, etc.)
* inlining
  * Function calls can be inlined (arbitrary depth) into the call site while still allowing to edit the body of the function that is being called.
* evaluating
  * Showing the result of automatic and continuous evaluation of some code related to the code being edited may help understanding the behavior and provide immediate feedback.
* testing
  * Showing the results of automatic and continuous testing  related to the code being edited may be shown inline for immediate feedback.
* stepping
  * TODO 
* mixing different domains
  * TODO
* sorting
  * TODO
* filtering
  * TODO