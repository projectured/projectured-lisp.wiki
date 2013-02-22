# Installation

This page describes how to install ProjecturEd and the required components for running, testing, and development.

## Common Lisp
Install a decent Common Lisp implementation such as [SBCL](http://www.sbcl.org/) or [CCL](http://ccl.clozure.com/).

### SBCL

Download a [binary](http://sbcl.org/platform-table.html) distribution package for your platform.
Extract and install the package using commands similar to the following.

```shell
bzip2 -cd sbcl-1.1.5-x86-linux-binary.tar.bz2 | tar xvf -
cd sbcl-1.1.5-x86-linux
sudo sh ./install.sh
```

### CCL

TODO

## Text Editor
Install a decent text editor such as 
[Emacs](http://www.gnu.org/software/emacs/) along with [SLIME](http://common-lisp.net/project/slime/) and [ParEdit](http://emacswiki.org/emacs/ParEdit).

### Emacs

TODO

### SLIME

TODO

### ParEdit

TODO

## ProjecturEd
Install the project and all other projects it depends on using [quicklisp](http://www.quicklisp.org/). 

### Quicklisp
Install quicklisp by running the following commands in a shell.

```shell
curl -O http://beta.quicklisp.org/quicklisp.lisp
sbcl --load quicklisp.lisp
```

Finish installing quicklisp by evaluating the following expression from the Common Lisp REPL started by the last shell command.

```common-lisp
(quicklisp-quickstart:install)
```

### Projects

Start the Common Lisp REPL and load quicklisp.

```shell
sbcl --load quicklisp.lisp
```

Install ProjecturEd by evaluating the following expression from the Common Lisp REPL started by the last shell command.

```common-lisp
(ql:quickload "projectured")
```

See also the page [Running](https://github.com/projectured/projectured/wiki/Running).