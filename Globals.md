Globals allow you to declare variables and functions in global scope and share them among all ZEUS scripts.

This works by prepending the **globals.sh** script in the **zeus** directory to every command before execution.

When using a Zeusfile, they can be declared in the *globals* setion.

> NOTE: if you need to access globals variables or function from your **.bashrc / .bash_profile**,
> simply add 'source ~/.bash_profile' to your **zeus/globals.sh**
