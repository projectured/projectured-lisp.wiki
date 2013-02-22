# Projection

A projection is a bidirectional transformation from one domain to another. It transforms the domain specific data structures of documents, selections and operations in both directions. The two directions are called the printer and the reader and they form two distinct algorithms. These algorithms are purely functional, they don't have any side effect on the documents, selections, operations, input devices or output devices.

There are different kind of projections. Most of the projections transform between two different problem domains. Some projections transform from and to the very same domain. Other projections are so generic that they are independent of domains. Finally, there are higher order projections that take other projections as arguments and form new projections by combining them.

## Printer

The printer is a complex (cut into pieces and highly-recursive) purely functional algorithm that transforms documents, selections and operations. The input of the printer is the document that is being edited, along with selections and pending operations. The output of the printer is a document in the domain of the output devices.

As the transformation goes towards the output devices selections and pending operations are also transformed from one domain to another. During this process at some stage they might become part of the output document. At the very end the printer must eliminate all selections and pending operations, so that its output can be directly written to the output devices.

In fact, the output is more than a domain document, it's an IO map (see later) that also describes the relations between the input and the output of the printer. The reader will use this IO map to identify parts of the document and to determine their relations when it's reading an operation. For example, when the user points with the mouse to a particular character on the screen, the reader can use the printer's IO map to determine all the details about how that character got there during the transformation of the printer.

## Reader

The reader (similarly to the printer but in the opposite direction) is a complex (cut into pieces and highly-recursive) purely functional algorithm that transforms documents, selections and operations. The input of the reader is a document in the domain of the input devices. The output of the reader is an operation in the domain of the document that is being edited.

As the transformation goes towards the domain of the document selections and operations are also transformed from one domain to another. For example, an operation that moves the cursor one line down in the string domain, might be transformed to a completely different operation in the tree domain by the reader using the IO map created by corresponding the printer.

Also similarly to the printer the reader could return an IO map that also describes the relations between its input and output. The printer could use this IO map to display how operations are derived from events. Interestingly, the whole cycle of the printer and the reader seems to be quite symmetric.

## IO map

An IO map is a data structure that describes the bidirectional relation between the input and output objects of a particular function application. That is a function instead of returning an output, returns an IO map. The IO map not only provides both the input and output objects, but any relation that can be found between them in both directions. It provides these relations through a functional interface for maximum flexibility. 

The simplest IO map belongs to the identity function that would return its input as its output. The returned IO map specifies that any part of the input object corresponds to the very same part of the very same output object. It also works the other way around, going from output to input. A substring function provides the relations between the characters of its input and output by remembering the indices it used. Functions that call other functions will use the returned IO maps to recursively build their own. More complicated functions have more complicated IO maps.

## Performance

Executing the printer (and to a less extent the reader) often is very expensive and it slows down the editor tremendously. In fact, the REPL is run for each character typed in, it's even run for each cursor movement for that matter. Therefore something has to be done to solve this problem.

One thing that helps to make them faster is utilizing multiple cores for the algorithms. This isn't that hard, because both of them are purely functional. Unfortunately, this solution alone might not be sufficient, because scaling with the document size is the real problem here.

Another way to make them faster is to make them lazy. Laziness for the printer means that only those parts of the document are computed that are actually written to the output devices. For example, laziness for the display output device is driven by the backend simply skipping those parts that fall outside the display. This makes the whole process much more scalable, because now running the printer takes time proportional to the display size.

Finally, the last way to make them faster is to make them incremental. Incrementality for the printer means that changes to the document that is being edited are most of the time very small and local. Sometimes they affect very small parts in the document of the output devices. Therefore it's a good idea to reuse the results of the previous transformation run as much as possible. And recompute only those parts in the output document that actually depended on the input document part that was changed.

Both laziness an incrementality can be simply provided by using a constraint based change propagation [library](http://dwim.hu/darcsweb/darcsweb.cgi?r=HEAD%20hu.dwim.computed-class;a=summary) in the printer and the reader algorithms. This solution trades a lot of memory for high speed, but still leaves the code simple.