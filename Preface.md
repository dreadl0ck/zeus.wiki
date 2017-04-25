**Why not GNU Make?**

GNU Make has its disadvantages:
For large projects you will end up with few hundred lines long Makefile,
that is hard to read, overloaded and annoying to maintain.

Also writing pure shell is not possible, instead the make shell dialect is used.
If you ever tried writing an if condition in a Makefile you will know what I'm talking about ;)

ZEUS keeps things structured and reusable:
The scripts can also be executed manually without ZEUS if needed,
and generic scripts can be reused in multiple projects.

Similar to GNU Make, ZEUS executes the script line by line,
and stops if executing line returned an error code != 0.

This Behaviour can be disabled in the config by using the **StopOnError** option.

Signals to the ZEUS shell will be passed to the scripts, that means handling signals inside the scripts is possible.

***Terminology***

Command Prompts:

```shell
# shell commands
$ ls

# ZEUS interactive shell prompt
zeus »
```

Usage Descriptions:

```shell
# no parentheses: built in commands
# [] parentheses: optional parameters
# <> parentheses: values that need to be supplied by the user
milestones [remove <name>] [set <name> <0-100>] [add <name> <date> [description]]
```

## Interactive Shell

ZEUS has a built in interactive shell with tab completion for all its commands!
All scripts inside the **zeus** directory (except for globals.sh) will be treated and parsed as commands.

To start the interactive shell inside your project, run:

```shell
$ cd project_folder
$ zeus
...
```