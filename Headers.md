A simple ZEUS header could look like this:

```shell
# ---------------------------------------- #
# @zeus-chain: clean
# @zeus-help: build project
# @zeus-args: name:String
# @zeus-build-number
# ---------------------------------------- #
# zeus build script
# this script produces the zeus binary
#
# it will be be placed in bin/$name
# ---------------------------------------- #
```

**Header Fields:**

Field                 | Description
--------------------- | ------------------------------------------------------------------------
*@zeus-chain*         | command chain to be executed prior to execution of the current script
*@zeus-args*          | typed arguments for this script
*@zeus-help*          | one line help text for command overview
*@zeus-deps*          | dependencies for the command
*@zeus-outputs*       | output files of the command
*@zeus-build-number*  | increase build number when this field is present
*@zeus-async*         | detach script into background

*All header fields are optional.*

The contents between the 2nd and 3rd separator lines,
are the manual text for the command.

The manual text can be accessed by using the **help** builtin:

```shell
zeus » help build

# zeus build script
# this script produces the zeus binary
#
# it will be be placed in bin/$name
```