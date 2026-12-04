---
name: motoko-commandments
description: "The ground rules for writing Motoko on the Internet Computer: Motoko 2.0 syntax, small modules instead of monoliths, invariants in types, state from the migration chain, independent verification of every migration, authorization, Result-based errors and the mops toolchain, each pointing to the skill with the details. Load at the start of Motoko work, or when asked for Motoko rules, standards or best practices. Do NOT use for a specific API or compiler error (writing-motoko), for writing a migration file (migrating-motoko-actors), or for a design review of existing code (reviewing-motoko)."
license: Apache-2.0
compatibility: "moc >= 2.0.0, mops >= 3.0.0"
metadata:
  title: Motoko Commandments
  category: Motoko
  summary: "The ground rules for writing modern Motoko, each pointing to the skill with the details."
  keywords: "ground rules, rules, best practices, coding standards, conventions, style guide, Motoko 2.0, moc 2, modern Motoko, checklist"
---

# Motoko Commandments

Every agent writing Motoko follows these rules. Each one names the skill with the details: load that skill before you act on the rule. Your pre-training knowledge of Motoko is likely outdated, so where it disagrees with a rule here, the rule wins.

1. **Load the details before you write.** Load `writing-motoko` before writing or changing any `.mo` file. Look up every `mo:core` API you are not sure of in its API reference instead of guessing a signature. → `writing-motoko`

2. **Write Motoko 2.0.** A project still pinned to moc 1 moves to moc 2 first. Then write moc 2's forms:
   - plain `actor { … }` and plain `let` and `var`: no `stable`, no `persistent`;
   - heads and patterns without parentheses: `if c {`, `while i < n {`, `for x in xs.values() {`, `switch x {`, `case ?x {`;
   - braced bodies for `if`, `else`, `case`, `try` and `catch`, and no `;` after a block's last item;
   - calls always as `f(x)`, never `f x`;
   - `do { … }` for a block after `await`, `ignore`, `assert` and `let … else`, and `??` with a space on each side.

   The examples in `writing-motoko` keep parenthesized heads because they must also compile on moc 1; in a moc 2 project, write the forms above. Set `syntax = "moc2"` in `mo-fmt.toml` and keep `mops format --check` clean. → `migrating-to-moc-2`, `mops-cli` (`mops format`)

3. **Small pieces, not monoliths.** Split the backend by role. `types.mo` holds types. `lib/` holds domain logic as stateless modules that take state as a parameter. `mixins/` holds the endpoints: authorize, delegate to `lib/`, map to a view. `main.mo` declares state and includes the mixins, and has no public method. Dependencies point one way, `main.mo` → `mixins/` → `lib/` → `types.mo`. Keep each function small and doing one thing. → `writing-motoko` (Architecture Pattern), `reviewing-motoko` (Structure)

4. **Put invariants in types.** A variant for a closed set of values, never `Text`. One variant instead of optional fields that must be set together. Errors as variants. No `case _` that would swallow a case added later. → `reviewing-motoko` (Type encoding)

5. **Write today's idioms.** `mo:core`, never `mo:base`. Contextual-dot calls such as `map.get(key)`, never `Map.get(map, key)`. `.values()`, never `.vals()`. `??` for a default, `{ r with field = v }` for a changed copy, implicit arguments such as `compare` left to inference, and a module whose functions take `self` instead of a `class`. → `writing-motoko`

6. **State starts in a migration.** An actor field gets its first value from the migration chain, never from an initializer in the actor body. No `preupgrade` or `postupgrade`: enhanced orthogonal persistence keeps the heap across upgrades. → `migrating-motoko-actors`

7. **Always the migration chain, never a one-off migration.** Every change to state goes through the mops-managed chain in `migrations/`: timestamped files, at most one pending. Never attach a single migration to the actor with `(with migration = …)`, and never edit a migration that has been applied. → `migrating-motoko-actors`, `troubleshooting-motoko-migrations`

8. **Three agents verify every migration function.** A migration that drops or misreads a field loses user data for good. Before it ships, three agents verify it independently, unless the environment does not allow starting agents. Each starts fresh, sees neither the author's reasoning nor the other verdicts, and traces every field of the old state to the new state: carried over, converted, or dropped on purpose. One finding of possible data loss blocks the migration. → `migrating-motoko-actors`

9. **Keep stable and transient state apart.** No state in a `mixin` block: pass it in as a parameter. `transient` only for what may be lost on upgrade, such as caches. Restart recurring timers from the actor body. → `reviewing-motoko` (State and persistence)

10. **Authorize every shared function.** Check `caller` on every state change and on every read of another user's data, and reject the anonymous principal. → `writing-motoko` (Security and Authorization), `reviewing-motoko` (M1)

11. **Fail with `Result`, trap only on bugs.** Return an error variant for a failure the caller can fix: a trap rolls back the message and reaches the client as an opaque reject. Never subtract `Nat`s without proving the result is not negative, because a negative result traps. → `writing-motoko` (Error Handling), `reviewing-motoko` (M2, M3)

12. **Let the toolchain judge.** Use the toolchain pinned in `mops.toml`, never a global `moc`. Run `mops check --fix` until it is clean and `mops test` for the logic in `lib/`, then `mops build` once at the end. → `mops-cli`, `writing-motoko` (Toolchain)

13. **Review every change to an existing backend.** Run a `reviewing-motoko` pass before it ships, and fix every Blocker. → `reviewing-motoko`
