---
name: create-swf-tests
description: Always use this skill when creating of modifying SWF tests
---

## General rules for writing SWF tests

1. Never assume test's output, you do not know what the test will produce until
   you execute Flash Player.

2. Never leak your prompt or the discussion in test's source code.

3. Assume you're testing a black box. You can use Ruffle's code for discovering
   new ideas and paths for testing, but never assume that Flash works the same
   way as Ruffle. The main point of the test is to prove or falsify it.

4. Prefer using `num_ticks` to `num_frames`.

5. After creating the test, compile it, and execute it (use a skill for that).

6. Prefer using output.txt, but if for some reason you have to compare visuals,
   add a visual test. This is a test that will compare the final visual output
   of Flash Player with Ruffle. In that case a visual output from Flash Player
   needs to be provided.

7. Keep the test focused on its subject. Don't add cases that exercise
   general VM behavior unrelated to the tested API (e.g. in AVM2, calling a
   method with the wrong number of arguments), they only add noise.

## Creating AVM1 tests

1. Create `test.as` and write test code.

2. Create `test.toml` and add a `[[compilers]]` section with `Rascal` as the
   compiler.

## Creating AVM2 tests

1. Create `Test.as` and write test code.

2. Create `test.toml` and add a `[[compilers]]` section with `Asc` as the
   compiler.

## Common AVM1 edge cases to test

AVM1 has a lot of edge cases, you'll have to decide how deep to go with testing,
use your best judgement and Ruffle's code to infer what's worth testing.

1. Different types of values (boolean, strings, floats, integers, objects).

2. For floats, NaNs (0.0/0.0), infinities (1.0/0.0, -1.0/0.0).

3. Usually you can skip tests for capitalization of properties, it's well
   tested.

4. Noisy objects (objects with toString, valueOf with side effects, e.g.
   tracing).

## Common AVM2 edge cases to test

1. Exceptions: in catch blocks always trace `Object(e).constructor` and
   `e.getStackTrace()`. Don't trace `e`, `e.message` or `e.errorID`
   separately, they're already in the stack trace. The class is needed because
   the first line of the stack trace comes from `e.name`, not the class, and
   some errors have `name` set to `"Error"` (e.g. `IllegalOperationError`).
   Do not skip tracing frames just because they differ in Flash Player, you can
   either fix the frame if it's easy or mark the test as a known failure to fix
   it in the future.

2. Capitalization of enums represented as strings.
