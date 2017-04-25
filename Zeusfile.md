Similiar to GNU Make, ZEUS allows adding all targets to a single file named Zeusfile.yml or Zeusfile.
This is useful for small projects and you can still use the interactive shell if desired.

The File follows the [YAML](http://yaml.org) specification,
but tabs are allowed and will be replaced with spaces before parsing.

There is an example Zeusfile in the tests directory.
A watcher event is automatically created for parsing the file again on WRITE events.

Use the globals section to export global variables and function to all commands.

If you want to migrate to a zeus directory structure after a while, use the *migrate-zeusfile* builtin:

```shell
zeus » migrate-zeusfile
migrated  10  commands from Zeusfile in:  4.575956ms
```