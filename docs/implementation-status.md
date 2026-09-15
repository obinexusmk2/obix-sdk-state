# Implementation status

This page exists so nobody has to read `src/index.ts` to find out what
actually runs. As of this writing: **nothing**. This is the single source
of truth for "is X implemented" — if it's not listed here as implemented,
it isn't.

## `createStateMachine(config)`

Runs without error, but the function body never references `config` in
any way — not `initialState`, not `states`, not `transitions`, not
`acceptingStates`, not `automatonType`. No validation (e.g. checking that
`initialState` matches a `State.id` in `states`, or that every
`Transition.from`/`.to` references a real state) happens either. Calling
it with a completely invalid config (empty `states`, an `initialState`
that matches nothing, duplicate `State.id`s) succeeds identically to
calling it with a well-formed one — the returned object is the same
throw-everything stub either way.

## Every `StateMachine` method

| Method | Behavior today |
|---|---|
| `transition(event)` | Throws `Error("Not yet implemented")`, synchronously, every call. |
| `minimize()` | Throws `Error("Not yet implemented")`, synchronously, every call. |
| `getStates()` | Throws `Error("Not yet implemented")`, synchronously, every call. |
| `isAccepting()` | Throws `Error("Not yet implemented")`, synchronously, every call. |
| `serialize()` | Throws `Error("Not yet implemented")`, synchronously, every call. |
| `merge(other)` | Throws `Error("Not yet implemented")`, synchronously, every call — `other` is never inspected either. |
| `getCurrentState()` | Throws `Error("Not yet implemented")`, synchronously, every call. |

There is no method that partially works, returns a stub value, or behaves
differently based on arguments. All seven are identical one-line throws.

## What this means practically

- **Do not call any `StateMachine` method in production code yet** — every
  call site will throw. If you need the type contract to compile against
  while the implementation catches up, that's exactly what this package
  supports today (types + factory signature); runtime usage does not work.
- **`config` validation cannot be relied on** — don't use
  `createStateMachine(config)` as an implicit schema check. It accepts
  anything shaped like `StateMachineConfig` (and, since nothing is read,
  arguably anything shaped like `any`) without complaint.
- **Tests**: `package.json`'s `test` script is currently
  `echo 'no tests yet'` — there is no test suite in this package to point
  to for expected behavior, unlike the sibling `obix-core-*` packages that
  ship an `__tests__/integration.test.ts`.

## What to check before trusting this doc

This file will go stale the moment someone implements a method. Before
relying on it:

1. Open [`src/index.ts`](../src/index.ts) and check whether
   `createStateMachine`'s returned object still has a one-line `throw` for
   the method you care about.
2. Check `package.json`'s `test` script — `"echo 'no tests yet'"` changing
   to an actual `vitest run` is a strong signal real behavior has landed.
3. If either has changed, treat this doc (and
   [state-machine-minimization.md](state-machine-minimization.md),
   [transitions-and-guards.md](transitions-and-guards.md),
   [automaton-types.md](automaton-types.md), all of which describe
   *intended* rather than *observed* behavior) as needing a rewrite against
   the real implementation rather than the type shapes alone.
