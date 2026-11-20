# Ruffle

Ruffle is a Flash Player emulator written in Rust. It runs natively on desktop
and in browsers through WebAssembly.

Read `CONTRIBUTING.md` and follow it. It covers reverse engineering
requirements, the AI tool use policy, code style, tests and commit messages.
`tests/README.md` documents SWF tests and `test.toml`. The rules below add to
those documents.

## Ground rules

- **Flash Player is the reference.** Correct behavior is whatever Flash Player
  does, not what Ruffle currently does, what the documentation says, or what
  seems reasonable. Measure Flash Player's behavior before you implement or
  change behavior. Don't assume Flash Player works the same way as Ruffle today.
- **Never write or edit `output.txt` by hand**, and never guess what it should
  contain. Expected output comes only from running the test in Flash Player.
  If you can't run Flash Player, ask the user for the output. This rule covers
  other expected files, such as `expected.png` or SOL files for shared objects.
- **Tests define behavior.** Don't weaken, remove or adjust a test to make it
  pass or to drop its `known_failure` marker. Fix the code instead. If a test
  can't pass yet, mark it with `known_failure = true` instead of changing what
  it expects. A known failure test asserts as much as a regular test, but in
  addition allows tracking changes and fixes. Adjust a test only when its output
  can't reasonably be matched (e.g. it depends on timing).

## Testing

There are skills for writing, compiling, executing and running SWF tests, and
for inspecting SWF files. Use a skill for that instead of working it out from
scratch.

- Don't run the whole test suite (thousands of tests) on every iteration. Run
  the tests you changed, then (based on your judgement) the rough category they
  belong to (e.g. `avm1`, `text`, `movieclip`).
- Before running tests decide what features need to be enabled, some tests
  require specific features to run (e.g. `imgtests`, `freetype`).
- Write tests as a black box: use Ruffle's code for ideas about what to test,
  but don't assume Flash Player behaves like Ruffle.
- Don't put predicted output values or details of your conversation with the
  user into test sources or their comments.

## Code

- Match the surrounding code's naming, idioms and comment density.
- Use US English in code, comments, commit messages and docs.
- Before you finish, run `cargo fmt --all` and
  `cargo clippy --all --tests -- -D warnings`. For changes in `web/`, run
  `npm run lint` and `npm test` in `web/`.

## Commits and pull requests

- Don't add AI authorship claims (e.g. `Co-Authored-By` trailers).
- Keep changes small. Put preparatory refactors in their own commits, or their
  own PRs, before the feature. Add SWF tests in separate `tests:` commits.
- Keep commit and PR descriptions concise. Explain *why*, not just what the diff
  shows, and leave out the obvious.
- Commit or push only when the user asks.
- `.agents/` and the root `AGENTS.md` aren't part of Ruffle. Never commit them
  to the Ruffle repository.
