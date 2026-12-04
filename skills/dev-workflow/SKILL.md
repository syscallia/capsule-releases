---
name: dev-workflow
description: How a development task is planned, split, verified and reported.
---

# Development workflow

Follow these steps for any task that changes code. They are about how the
work is done, not about what the task asks for: where the task says
otherwise, the task wins.

## 1. Understand before changing

- Read what the task touches: the code, its tests, and how the project is
  built and tested (its README, its build files, its CI configuration).
- Say, in one or two sentences, what will be different when the task is
  done. If that cannot be said yet, find out what is missing before going on.

## 2. Plan in small pieces

- Split the work into pieces that can each be finished and checked on their
  own, in an order that leaves the project building and its tests passing
  after each piece.
- Keep the change as small as the task allows: no refactoring, renaming or
  reformatting that the task does not need.

## 3. Make the change

- Follow the conventions of the code around the change: its names, its
  layout, its error handling, the way its tests are written.
- A change in behaviour comes with a test that fails without it.
- No new dependency unless the task cannot be done without one; when one is
  added, the report says so and why.

## 4. Verify

- Build the project and run its tests the way its CI does, from a clean
  state, before calling the work finished.
- Run what the project uses to check formatting and to analyse the code, if
  it has such tools.
- Read the whole diff once more as a reviewer would: nothing unrelated,
  nothing left over (debug output, commented-out code, stray files).

## 5. Report

- What changed and why, in a few sentences.
- How it was verified: the commands that were run, and how they ended.
- What was left out, what is uncertain, and what is the user's to decide.
