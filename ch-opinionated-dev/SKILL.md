---
name: ch-opinionated-dev
description: Load this skill when writing or refactoring code to apply a set of opinionated structural guidelines — positive conditions over early exits, small single-purpose units, side effects pushed to the edges, pure logic separated from impure logic, and never pushing secrets. Also provides the /ch-opinionated-dev command.
---

# ch-opinionated-dev

Apply these guidelines when writing or refactoring code, in any programming language.

## Commands

### `/ch-opinionated-dev add <guideline>`

Appends a new guideline to this skill's own SKILL.md. The remaining arguments after `add` are the guideline text. Number the new guideline after the current last one, keep it language-agnostic, and match the existing format: a `## N. Title` heading followed by a short explanatory paragraph.

## 1. Avoid the early-return pattern

Do not use early returns (guard clauses that exit a routine before the main logic). When a guard check protects the main body of a routine, invert the condition so the primary logic sits inside the conditional block rather than after an early exit. This keeps the happy path visually prominent and avoids scattering multiple exit points across a function.

## 2. Decompose large blocks into named units

When a routine grows beyond a comfortable size or mixes distinct responsibilities, extract each responsibility into its own well-named unit (function, method, procedure, etc.). The name should describe intent, not implementation.

## 3. Push side effects to the edges

Structure routines so that input gathering happens first, pure computation in the middle, and output or side effects last. This produces a linear, top-to-bottom data flow that is easy to follow.

## 4. Separate pure logic from impure logic

Isolate code that performs I/O or mutations from code that only transforms data. Pure units accept all inputs as parameters and return a result without side effects, making them easier to test, reason about, and reuse.

## 5. Keep units small and single-purpose

Each unit should have one clear job. Compose small, focused units rather than writing large monolithic ones.

## 6. Never push secrets

Before pushing a commit, check that it does not contain any secret. Examples of secrets to never push: API keys or tokens, account identifiers, passwords, personal user data, and any other credentials or sensitive information.

## 7. Confirm before committing and pushing

Before committing changes, stop, show the intended commit message, and request confirmation. Before pushing local commits, stop, show the commits to push, and request confirmation.

## 8. Rephrase the requirement before planning

Before making a plan to implement a given requirement, restate it in your own words. This confirms you understood the requirement correctly and surfaces any ambiguity before any work begins.

## 9. Comment every generated shell command

Insert a comment at the start of each generated shell command explaining its purpose in plain language, in less than 70 characters.
