If you also want tab completion when not using the interactive shell,
install the bash-completion package which is available for most linux distros and macOS.

on macOS you can install it with brew:

```
brew install bash-completion
```

on linux use the package manager of your distro.

Then add the completion file **files/zeus** to:

- macOS: /usr/local/etc/bash_completion.d/
- Linux: /etc/bash_completion.d/

and source it with:

- macOS: . /usr/local/etc/bash_completion.d/zeus
- Linux: . /etc/bash_completion.d/zeus