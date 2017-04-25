ZEUS has automated tests for its core functionality.

run the tests with:

```
zeus » test
```

Without failed assertions, on macOS the coverage report will be openened in your Browser.

On Linux you will need to open it manually, using the generated html file.

To run the test with race detection enabled:

```shell
zeus » test-race
```

> NOTE: This is still work in progress.