---
name: create-swf-tests
description: Always use this skill when creating or modifying SWF tests
---

## General rules for writing SWF tests

1. Never assume test's output, you do not know what the test will produce until
   you execute Flash Player.

2. Write comments in test sources for a reader with zero context: someone
   who opens the test for the first time and hasn't seen your prompt or the
   discussion. After reading the comments and the code they must understand
   what the test does and why.

   Don't just repeat the code, provide high-level descriptions so that the
   reader can consult the code to learn details.

   Tests describe Flash Player's API, not Ruffle. Never mention Ruffle's code
   in test sources.

   Never leak your prompt or the discussion in test's source code. Comments
   never describe Flash Player's output or behavior (e.g. "throws",
   "is ignored"), that's what output.txt is for. Assumptions and inferences
   about Flash Player's behavior don't belong there either, add them as
   comments to Ruffle's code instead.

3. Assume you're testing a black box. You can use Ruffle's code for discovering
   new ideas and paths for testing, but never assume that Flash works the same
   way as Ruffle. The main point of the test is to prove or falsify it.

4. `num_ticks` is required, but only Ruffle stops after that many ticks. Flash
   Player keeps running until the timeouts of the execution. Make the test stop
   producing output by itself after its last case (e.g. remove `enterFrame`
   listeners, stop timers), otherwise Flash Player's output depends on how long
   it ran.

5. After creating the test, compile it, and execute it (use a skill for that).

   Pay attention to how long the test takes to execute, both in Flash Player and
   in Ruffle. Tests may take unexpectedly long, even when they look simple or
   their output is short.

   Read the output and make sure that every case tests what it's supposed to:
   that it doesn't fail in the test's own code, and that the output shows the
   effect of what the case does. Label the cases so that every line of the
   output can be matched to its case, also when values print the same way (e.g.
   `1` and `"1"`).

   Cases shouldn't influence each other. Create new objects for every case, and
   move cases that change shared state (e.g. the root) to the end.

6. Prefer using output.txt, but if for some reason you have to compare visuals,
   add a visual test. This is a test that will compare the final visual output
   of Flash Player with Ruffle. In that case a visual output from Flash Player
   needs to be provided.

7. Keep the test focused on its subject. Don't add cases that exercise
   general VM behavior unrelated to the tested API (e.g. in AVM2, calling a
   method with the wrong number of arguments), they only add noise.

8. Choose the SWF version deliberately, don't copy it from another test.
   Every SWF requires a version. If there's potential for the behavior to
   depend on the SWF version, check a few versions spanning the range (e.g. 9
   and 43 for AVM2, or 5, 8 and 43 for AVM1) to make sure it doesn't. If it
   does, assert on the versions where it changes, e.g. 12 and 13 if it changed
   in 13. It may change more than once, so check the versions in between too.
   If it doesn't, keep a single version in the test: the other versions
   were only a check, and testing all of them adds nothing. Keep in mind that
   lower SWF versions are missing some features.

   Put each asserted version in its own subdirectory with the same sources
   (e.g. `example_test/swf7` and `example_test/swf8`).

   When a test loads SWFs with different versions, consider that the version
   may come from different SWFs: the one that contains the code, the caller,
   the root, or the base clip.

   Behavior may also depend on the player version (`[player_options] version`).
   Ruffle doesn't ignore SWF versions newer than the emulated player supports
   (a known limitation), so keep the SWF version within what the player
   supports.

9. Flash Player's behavior may also depend on the platform it runs on. If
   there's potential for that, compare the outputs from Windows and Linux. If
   you can't run Flash Player on one of them, ask the user for the output and
   whether you should investigate other platforms.

   If the outputs are the same, don't set the platform. If they differ, Windows
   is the reference, because most SWFs were made for it. Set
   `player_options.platform` to the platform the output comes from. When the
   difference is relevant to the tested API, assert on both platforms using
   subtests, each with its own `platform` and `output_path`. Don't drop cases
   only because they differ between platforms.

10. If the test needs content defined by tags rather than created by
    ActionScript (e.g. shapes, buttons, library symbols, fonts, sounds, multiple
    frames), use `Swfasm` as the compiler, both for AVM1 and AVM2.

11. When the output depends on fonts (e.g. text metrics, wrapping, autosize),
    use an embedded font or a device font set in `test.toml`. Otherwise Flash
    Player and Ruffle render with different fonts, and their outputs can't be
    compared.

12. Flash Player's trace output may not preserve unusual characters (e.g.
    control characters, null bytes). Trace strings that may contain them
    escaped, e.g. with `escape()` or as char codes.

13. When the test is finished, read this skill again and check the test against
    every rule. Rules are easy to miss when writing, especially in helpers and
    when creating many tests at once.

## Creating AVM1 tests

1. Create `test.as` and write test code.

2. Create `test.toml` and add a `[[compilers]]` section with `Rascal` as the
   compiler.

3. Rascal optimizes the code by default, which may hide the behavior you want
   to test. Disable optimizations when needed:

   ```toml
   optimizations = {
       fold_constants = false,
       promote_variables_to_registers = false
   }
   ```

   - `fold_constants`: constant expressions using `+`, `-` and unary operators
     (e.g. `-0`, `"a" + 1`) are evaluated at compile time, so the VM never
     executes the operation.
   - `promote_variables_to_registers`: local variables become registers, which
     changes what e.g. `eval`, `delete`, `with` or scope lookups see.

4. Rascal emits SWF 5+ actions (e.g. `Add2`, `Equals2`) regardless of
   `swf_version`. To test older actions (e.g. `Add`, `Equals`), or any exact
   bytecode, use an inline `@PCode { ... }` block (see `avm1/add_swf4`).

## Creating AVM2 tests

1. Create `Test.as` and write test code. `Test` must be a public class in the
   top-level package extending `Sprite` or `MovieClip`.

2. Create `test.toml` and add a `[[compilers]]` section with `Asc` as the
   compiler, with `class = "Test"` and `scripts = ["Test.as"]`.

3. A SWF compiled by `Asc` has a single frame, and its stage size, frame rate
   and background color come from
   `[SWF(width="...", height="...", frameRate="...", backgroundColor="#...")]`
   on `Test`. When you need more control over the SWF, use `Swfasm`.

## Covering the input domain

Many tests will have multiple variables that the tested result depends on (e.g.
arguments, state). You can think of them as axes from a multi-dimensional
input domain. The goal is to cover the whole domain, but not cause the tests
to execute for a very long time.

Testing the full cross product would be best, but often it results in an
unreasonable number of test cases. It's usually caused by duplication, e.g.
the logic is very simple and depends on one or two axes only, or there are many
independent pieces of logic that each depend on a smaller number of axes. In
that case instead of covering the whole domain, identify those axes and the
duplication between them. If the result doesn't depend on some axis, iterate over the axis in
a separate loop to test that it doesn't influence the result, but don't cross
it with all other cases. Repeated values in the output aren't duplication:
tracing a value again to show that it didn't change, or the same error for
different inputs, are assertions.

Sometimes the cross product will produce unique results, in which case it's fine
to keep it and make the test larger. In order to identify duplication, you'll
often have to run throwaway probes in Flash Player (use a skill for that) to
get the data and decide what cases to include in the final test.

Prefer overtesting to undertesting. Remember: ideally we would brute-force every
combination, but tests have to finish at some point, so if output.txt grows over
a few thousand lines or you suspect the test might be getting too big, make sure
execution times are reasonable.
The moral of this story is: test a lot of cases, but be wary of the O(k^n)
complexity.

## Common edge cases to test

Edge cases are where implementations differ the most, so they're the main
part of a test, not an addition to the obvious cases. Before writing the test,
go through the lists below and through the special cases in Ruffle's code, and
decide which of them apply.

1. Noisy objects (objects with `toString`, `valueOf` with side effects, e.g.
   tracing). They show whether, when and in which order arguments are coerced,
   e.g. before or after other arguments are validated.

2. Copy vs reference: check whether a getter returns the same object every
   time or a copy (e.g. `filters`, `transform.matrix`), and whether modifying
   the returned object, or the object passed to a setter afterwards, affects
   the original.

3. Events and callbacks fired during a call (e.g. `addChild` dispatching
   `added`, setters triggering callbacks). Trace from them to show their order
   relative to the call, and check what happens when they modify the object
   while the call is in progress.

4. Timing: check whether an effect is visible immediately, on the next frame,
   or only after rendering. Use enough `num_ticks` to observe it, and keep in
   mind Flash Player needs enough time when executing the test.

5. Enumeration order (e.g. `for..in`) is usually fine to include in the
   output, it's observable behavior too. Avoid depending on it only when
   there's a good reason, e.g. it isn't deterministic (execute the test several
   times to check).

## Common AVM1 edge cases to test

AVM1 has a lot of edge cases, you'll have to decide how deep to go with testing,
use your best judgement and Ruffle's code to infer what's worth testing.

1. Different types of values (boolean, strings, floats, integers, objects,
   `undefined`, `null`). In SWF 6 and lower, `undefined` converts to `""` in
   concatenation, so `trace("x: " + v)` can't tell it apart from `""`, trace
   `typeof v` as well.

2. For floats, NaNs (0.0/0.0), infinities (1.0/0.0, -1.0/0.0), integer boundaries
   (2^31, 2^32), negative and fractional values.

3. Numeric strings: with whitespace (`" 5"`), hexadecimal (`"0x10"`),
   exponents (`"1e3"`), empty (`""`).

4. Usually you can skip tests for capitalization of properties, it's well
   tested.

5. Property flags and location: use `ASSetPropFlags` to reveal hidden
   properties, check whether a property lives on the prototype or on the
   instance (`hasOwnProperty`), and whether it's enumerable, deletable and
   writable.

6. Number of arguments: missing, explicitly `undefined`, `null` and extra
   arguments often behave differently in AVM1 builtins.

7. Builtins rarely throw errors, they usually fail silently. Check return
   values and the state after the call.

8. When checking the state after a call, make sure the call is expected to
   change it, e.g. set the value to something else beforehand. Otherwise a call
   that does nothing can't be told apart from a call that sets the same value
   it already had.

9. Throwing code passed as arguments (e.g. a `valueOf` or `toString` that
   throws): check whether the error propagates out of the call or is swallowed,
   and which side effects of the call happened before it was thrown.

10. Paths to clips (e.g. `"../clip"`, `"_parent.clip"`): try relative and
    absolute ones, code running in a clip other than the root, and both ways of
    calling (see the pitfalls below), as they're resolved from different clips.

## Common AVM1 pitfalls

These make a test check something else than intended, usually without any
error.

1. `Function.call` and `Function.apply` aren't equivalent to calling a method
   directly. Builtins may behave differently, e.g. resolve paths from another
   clip. Call the tested method directly, also in helpers that take a variable
   number of arguments, and test `call` and `apply` as separate cases.

2. In SWF 6 and lower, names are case-insensitive, so a variable can hide a
   class (e.g. `xml` hides `XML`, `array` hides `Array`). Name variables so that
   the same source works in every version.

3. SWF 5 doesn't have closures, `call`, `apply`, `instanceof` or
   `hasOwnProperty`, and its strings consist of bytes. Pass values to callbacks
   as properties instead of capturing them.

4. Methods added in newer versions are hidden in older ones, and calling them
   does nothing. When a helper needs such a method, make it available with
   `ASSetPropFlags(object, name, 0, flags)`, where `flags` are the version flags
   of the property. Use it also to check whether the behavior itself depends on
   the version, or only the availability of the method.

5. `tellTarget` changes where variables are looked up too. Copy the values used
   inside it to local variables first.

6. Some values depend on the environment and not on the test, e.g. the mouse
   position. The window of the player may not be active yet when the first
   frame runs, which affects focus, so run such cases a few frames later.

7. Don't test negative zero, AVM1 code can't tell it apart from zero.

## Common AVM2 edge cases to test

1. Exceptions: in catch blocks always trace `Object(e).constructor` and
   `e.getStackTrace()`. Don't trace `e`, `e.message` or `e.errorID`
   separately, they're already in the stack trace. The class is needed because
   the first line of the stack trace comes from `e.name`, not the class, and
   some errors have `name` set to `"Error"` (e.g. `IllegalOperationError`).
   Do not skip tracing frames just because they differ in Flash Player, you can
   either fix the frame if it's easy or mark the test as a known failure to fix
   it in the future.

2. Run each case through a helper that catches exceptions, so that one
   exception doesn't prevent the remaining cases from running.

3. Capitalization of enums represented as strings.

4. Coercion of values: `int` and `uint` overflows, negative values passed as
   `uint`, `NaN` passed as `int`, `null` vs `undefined`. Keep test values
   untyped (`*`, array elements, untyped helper parameters). A typed variable
   or parameter coerces the value in the test's own code (e.g.
   `var n:int = NaN` is already `0`), so the API never sees the original
   value.

5. Sealed vs dynamic classes and subclassing: adding properties to instances,
   subclassing builtins, overriding their methods, and calling builtin methods
   on subclass instances.
