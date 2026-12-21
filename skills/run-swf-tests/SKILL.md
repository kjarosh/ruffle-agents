---
name: run-swf-tests
description: Run SWF tests from tests/
---

To run a specific SWF test, use the following command:

```bash
cd tests && cargo test -- --exact avm1/example_test
```

You can also run tests by matching parts of the test name, which is useful for
running a fast test suite about a particular area, e.g.:

```bash
cd tests && cargo test matrix
```

By default, visual tests will not be run, in order to run them as well, enable
`imgtests` feature like so:

```bash
cd tests && cargo test --features imgtests -- --exact avm1/example_test
```

Note that you're passing a relative path to the test, you should use `/` instead
of `::`.

The whole SWF test suite is very large (5k tests), prefer running either
specific tests or a subset of them (e.g. "avm1", "avm2", "gnash", etc.). Run the
whole suite when you're fairly confident that it will pass or you really need to
do it. You shouldn't be running the whole suite every iteration because it will
take a long time.

This is an example output from running tests:

```
running 1 test
test avm1/example ... FAILED

failures:

---- avm1/example ----
assertion failed: `(ruffle_actual == flash_expected)`

Diff < left / right > :
<actual
>expected

failures:
    avm1/example

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 5 filtered out; finished in 0.20s
```

Note that some tests output PASSED or FAILED as part of output.txt. Ruffle
should aim for matching the expected output, not maximizing output lines with
PASSING---it's a common trap with gnash tests, sometimes some assertions in
Flash Player fail as well.
