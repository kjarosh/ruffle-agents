---
name: compile-and-execute-swf-tests
description: Compile SWF tests in tests/ from their sources and execute them in Flash Player to obtain the expected output.txt. Use after creating or modifying a test's sources, or whenever you need to know how Flash Player behaves.
---

All commands below use `cargo testutils` (an alias for `cargo run --package
tests --`) and are run from the repo root. Test names are paths relative to
`tests/tests/swfs`, e.g. `avm2/example_test`, always with `/`.

## Filtering tests

Both `compile` and `execute` take the same filter options:

- `--exact avm2/example_test`: only that test.
- `avm2/example`: every test whose name contains the string.
- `--skip <FILTER>`: skip matching tests (can be repeated).

`execute` refuses to run without a filter. Prefer `--exact`, executing many
tests at once is slow and easily overwrites outputs you didn't intend to touch.

## Compiling

```bash
cargo testutils compile --exact avm2/example_test
```

- Only tests with at least one `[[compilers]]` block in `test.toml` can be
  compiled. Tests without it are skipped, so their SWFs can't be changed this
  way.
- Each `[[compilers]]` block produces its `target` (e.g. `test.swf`). A test
  can have several (e.g. a loader and child SWFs), all of them get compiled.
- Compiling overwrites existing outputs, don't delete SWFs beforehand.
- Compiled SWFs are committed together with sources.
- `cargo test` recompiles tests silently before running them, but CI runs with
  `RUFFLE_TEST_OPTS="--compile-mode=compile-and-verify"`, which fails when the
  committed SWF doesn't match its sources.

## Executing in Flash Player

Only Flash Player output decides what's correct. Never write or edit
`output.txt` by hand, and never guess what it should contain.

Do not search for Flash Player on the user's computer. Check whether
`.flash_players.toml` in the repo root lists any players. If it doesn't, ask
the user to provide `output.txt` (or to configure a player).

The usual command compiles and executes in one go:

```bash
cargo testutils execute --exact avm2/example_test --compile --save-output
```

- `--compile`: compile before executing, so `compile` is not needed as a
  separate step.
- `--save-output`: write the result to the test's expected output (`output.txt`,
  or `output_path` from `test.toml`), overwriting it. Without it the output is only printed
  after `Test output:`, which is handy for probes and for checking output
  before saving it.
- `--max-duration <SECS>` (default 3) and `--max-idle <SECS>` (default 0.5):
  Flash Player is killed after this total time, or after this long without new
  log output. Increase them for tests that wait (timers, `Loader`, sounds, many
  ticks, long computations), otherwise output gets truncated.
- `--skip-no-player`: skip tests requiring a player version that isn't
  configured instead of panicking.

Behavior worth knowing:

- The player version comes from `[player_options] version` in `test.toml`,
  falling back to Ruffle's default. A matching entry must exist in
  `.flash_players.toml`.
- `log_warnings` (default `true`) controls whether Flash's debugger
  warnings/errors are logged. Set `log_warnings = false` when Flash emits debug
  warnings that Ruffle doesn't reproduce and they're not the point of the test.
- Each subtest (from `[subtests]`) is executed separately with its own output.
- `execute` does not run the test in Ruffle. It doesn't emulate `num_ticks`,
  `num_frames`, image comparisons, fonts, etc.; Flash runs until the timeouts
  hit.
- Visual output (image comparisons) cannot be obtained this way.

### Troubleshooting

- Panic with `NotFound` in `tests/src/flashplayer/environment/linux.rs`: Flash
  Player couldn't write its log. This happens inside a sandbox, rerun the
  command without it.
- Empty or truncated output:
  - Some Linux Flash Player builds produce no output at all for large SWFs
    (roughly 4KB+ of bytecode). Make the test produce less bytecode
    (e.g. remove duplication, use helper functions and loops), or ask the user
    whether they prefer to run it manually. Splitting it into several tests is
    the last resort, one test is preferred.
  - The test may have been killed too early, increase `--max-idle` and
    `--max-duration`.
- The user may prefer running tests manually (e.g. on a VM) even with
  `.flash_players.toml` configured. Respect that, compile the test and ask for
  `output.txt`.

## Typical workflow

1. Write or modify sources and `test.toml` (use a skill for that).
2. Run `cargo testutils execute --exact <test> --compile --save-output`.
   When investigating behavior, it's fine to create a throwaway probe test
   (e.g. `tests/tests/swfs/avm1/__tmp`), just delete it afterwards.
3. Check that the saved output looks sane (i.e. the test ran to completion,
   it's not truncated). If it doesn't, fix the cause and rerun.
4. Run the test in Ruffle (use a skill for that).
5. Commit sources, compiled SWFs, `test.toml` and `output.txt` together.
