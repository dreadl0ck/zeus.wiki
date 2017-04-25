For parsing the header fields, golang RE2 regular expressions are used.

ANSI Escape Sequences are from the [ansi](https://github.com/mgutz/ansi) package.

The interactive shell uses the [readline](https://github.com/chzyer/readline) library,
although some modifications were made to make the path completion work.

For shell script formatting the [syntax](https://godoc.org/github.com/mvdan/sh/syntax) package is used.

Heres a simple overview of the architecure:

![alt text](https://github.com/dreadl0ck/zeus/blob/master/wiki/docs/zeus_overview.jpg "ZEUS Overview")