From github:

```shell
$ go get -v -u github.com/dreadl0ck/zeus
...
```

> NOTE: This might take a while, because all assets are embedded into the binary to make it position independent. Time to get a coffee

ZEUS uses ZEUS as its build system!
After the initial install simply run **zeus** inside the project directory,
to get the command overview.

Initial install from source:

```shell
$ godep go install
...
```

When developing install with:

```shell
$ zeus install
...
```