---
name: increase-test-coverage
description: Write new SWF tests for parts of Ruffle that existing tests don't exercise, using a coverage report to find them. Use only when the user explicitly asks to increase test coverage.
---

Use this skill only when the user asks for it. Don't use it while developing a
feature or fixing a bug: in Ruffle, tests come first, and writing the code
first and adding tests afterwards is the wrong way around.

## Goal

The result is a set of new SWF tests that check behavior the existing tests
don't. Such tests:

- fill gaps left by code that was merged without enough tests,
- expose places where Ruffle's implementation is incomplete or wrong,
- protect against future regressions,
- give whoever implements or fixes the behavior later a test to work against.

A new test may fail in Ruffle. That is expected: mark it with
`known_failure = true` and leave Ruffle's code alone, fixing it is not part of
this skill.

## Coverage is a hint, not a target

Only SWF test coverage matters here, i.e. the code that runs when the tests in
`tests/tests/swfs` run.

Use the coverage report to learn which parts of the codebase lack tests, so
that new tests go where they add the most value:

- Uncovered lines and branches point at behavior that no test checks.
- You don't have to cover any particular line. A good test checks Flash Player
  behavior worth knowing, whether or not it hits the uncovered code.
- Don't measure coverage again to confirm that a new test hits the lines.
- Overlap with existing tests is fine, as long as it doesn't noticeably grow
  the repository or slow down the test suite.
- Don't pick an area because of code that is intentionally not implemented,
  such as stubs marked with `avm1_stub!`, `avm2_stub_method!` (and its
  getter/setter variants) or `stub_method` in ActionScript sources. The goal
  is to test what Ruffle already implements, not to explore features it
  doesn't support yet.
- A stub doesn't exclude its API from a test that sweeps a group it belongs
  to. When a test covers a set of related APIs (e.g. all display properties of
  a class), include the stubbed ones too, so that the test checks the whole
  group and is ready when the stub gets implemented.

The CI job "Coverage Report" uploads an `llvm-cov` artifact with an HTML report
and `coverage.lcov`. If you don't have a report, ask the user for one.

## Writing the tests

How many tests to write depends on what the user asks for. A request for many
tests doesn't lower the bar for any of them. Getting a single test right can
take a dozen iterations, so a large set simply takes a long time.

For each test:

1. Pick an area that lacks tests, then choose the test's name and rough scope.
   Look at existing tests in that area to see what a typical scope is.
2. Keep the scope wide. Every test has a fixed cost to load and run, so add
   related cases instead of writing several tiny tests.
3. Create the test (use a skill for that). Before writing it, decide which
   edge cases to test and which of them to combine. Most bugs are in edge
   cases, so they're the main part of the test.
4. Compile the test and run it in Flash Player (use a skill for that).
5. Read Flash Player's output and check that each case makes sense. The output
   often suggests more cases worth adding, and sometimes shows that some cases
   are redundant. Look for results that surprise you or differ from Ruffle's
   code, and add cases around them. Update the test and go back to step 4.
6. Stop when the test covers the behavior well enough that someone who later
   sees it fail can tell what to fix. Don't go further than that.
7. Run the test in Ruffle. If it fails, mark it with `known_failure = true`.
8. If the test panics, don't artificially increase number of tests just to
   assert on non-panicking test cases. Try committing a small patch fixing the
   panic instead. Measure what Flash Player does in that case first, don't
   assume it (e.g. that numbers wrap on overflow). If the patch deliberately
   does something else, explain it in a comment.

Then pick the next area and repeat.
