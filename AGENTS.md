# Agent rules

- **DO NOT MERGE ANYTHING TO MAIN BRANCH**
- When merging from the `main` branch into the `dev` branch, ensure that features developed on the `dev` branch are not removed or overwritten.

## Testing

- Run `cargo check --workspace --tests` first. It is fast and catches APIs that a merge removed.
- Judge results with `cargo nextest run --workspace` (about 40 seconds). All tests must pass.
  - nextest runs each test in its own process. The tests need that, because they use process-global state (for example, the cold start can be claimed once, and a loaded DLL stays loaded).
  - Do not judge results with `cargo test`. It runs all tests of a crate in one process. About 12 tests then fail with `--test-threads=1`, and about 50 UI tests fail in a parallel run. Those failures are not regressions.
- A regression is a test that fails under nextest and still fails when run alone (`cargo nextest run -p <crate> -E 'test(=<name>)'`).
- To compare with a baseline commit in a `git worktree`, give it its own `CARGO_TARGET_DIR`.
  - The worktrees have the same crate names and versions. A shared target dir mixes their build output and gives false errors (for example, `unresolved import arke_core::path::key`).
  - If that happens, run `cargo clean -p arke-core -p arke-remote -p arke-indexd -p arke-ui -p arke-platform -p arke-app`.
