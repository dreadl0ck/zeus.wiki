For each target you can define multiple outputs files with the *@zeus-outputs* header.
When all of them exist, the command will not be executed again.

example:

```shell
# @zeus-outputs: bin/file1, bin/file2
```

The *@zeus-deps* header allows to specficy multiple commands, which output files must ALL exist, prior to execution of the current command. If this is not the case, the dependency command will be executed prior to execution of current command.

Since Dependencies are normal ZEUS commands, they can have arguments.

example:

```shell
# @zeus-deps: command1 <arg1> <arg2>, command2, ...
```