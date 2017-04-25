Keybindings allow mapping ZEUS or shell commands to Ctrl-[A-Z] Key Combinations.

    Usage:
    keys [set <KeyComb> <commandChain>]
    keys [remove <KeyComb>]

To see a list of current keybindings, run *keys* in the interactive shell:

```shell
zeus » keys
Ctrl-B = build
Ctrl-S = git status
Ctrl-P = git push
```

To set a Keybinding:

```shell
zeus » keys set Ctrl-H help
```

> NOTE: use [TAB] for completion of available keybindings

To remove a Keybinding:

```shell
zeus » keys remove Ctrl-H
```

> NOTE: some key combination such as Ctrl-C (SIGINT) are not available because they are handled by the shell