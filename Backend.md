# Backend

A backend is a way of communicating with the outside world. Since the reader and the printer are purely functional algorithms, the backend provides the missing IO operations. The editor supports multiple different backends.

* SDL
  * prints to a native [SDL](http://code.google.com/p/lispbuilder/wiki/LispbuilderSDL) window of the operating system, and reads keyboard and mouse events
* WEB
  * prints to the [WEB](http://dwim.hu/darcsweb/darcsweb.cgi?r=HEAD%20hu.dwim.web-server;a=summary) browser using Ajax and JavaScript, and reads keyboard and mouse events (although not yet properly)
* SLIME
  * prints to a [SLIME](http://common-lisp.net/project/slime/) [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) in [Emacs](http://www.gnu.org/software/emacs/), it doesn't support reading events at all
