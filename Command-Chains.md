Targets (aka commands) can be chained, using the **->** operator

By using the **@zeus-chain** header field you can specify a command chain (or a single command),
that will be run before execution of the target script.

```shell
#!/bin/bash

# define a build chain that will be run prior to execution of this script
# @zeus-chain: clean -> build
```

This command chain will be executed from left to right,
each of them can also contain a chain commands and so on...

You can also run command chains in the interactive shell.
This is useful for trying out chains and see the result instantly.

A simple example:

```shell
# clean the project, build for amd64 and deploy the binary on the server
zeus » clean -> build-amd64 -> deploy
```