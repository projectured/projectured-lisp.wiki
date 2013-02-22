# Editor

The projectional editor communicates with the user in a similar way to the well known and widely used [read-eval-print loop](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop). Simply speaking the REPL is a very powerful and generic way to talk to the computer. The main difference from the standard REPL is that it has to handle different kind of input and output devices simultaneously. These IO devices include among others a keyboard, a mouse and a graphical display as a bare minimum.

## Read-Eval-Print Loop
The standard REPL prints characters to a single character output device. The generalized REPL prints (projects) the document to all output devices simultaneously. For example, printing to a graphical display needs a projection from the domain being edited to the graphics domain (the domain of the output device).

The standard REPL reads characters from a single character input device. The generalized REPL reads (projects) from all input devices simultaneously to the document. For example, reading from a keyboard needs a projection from the keyboard domain (the domain of the input device) to the domain being edited.

![REPL](http://s8.postimage.org/8f0b83qd1/REPL.png)

## Running
The editor takes a document from a problem domain and a projection capable of printing from and reading into that domain. It also needs to know the IO devices and have a backend that can actually do the IO on them.

In real world applications the document is not just a simple document of a single problem domain. It's rather a complex nested data structure that contains a mixed set of documents including graphical widgets such as menus or scroll bars. Similarly the projection is more complex than simply transforming the document of a single problem domain. It must be a compound projection that is able to handle the mixed data structure.