# Running

Currently, you can only run ProjecturEd from the Common Lisp REPL. Load the test system for one of the supported backends such as SDL.

```common-lisp
(asdf:load-system :projectured.sdl.test)
```

After the test system is loaded switch to the test package to be able to run the tests directly.

```common-lisp
(in-package :projectured.test)
```

Finally, run one of the provided tests such as the one for the JSON domain.

```common-lisp
(test/editor/json)
```

This command should open the projectional editor in a new window with a test JSON document. The available editing gestures are described in the projection pages of the wiki.

There are many other tests that you can run directly from the test package. All of them have a name that start with test/.