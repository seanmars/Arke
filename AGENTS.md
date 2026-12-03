# Agent rules

- **DO NOT MERGE ANYTHING TO MAIN BRANCH**
- When merging from the `main` branch into the `dev` branch, ensure that features developed on the `dev` branch are not removed or overwritten.

## Testing

- Run `cargo check --workspace --tests` first. It is fast and catches APIs that a merge removed.
- Judge results with `cargo test --workspace -- --test-threads=1` (about 2 minutes).
  - Parallel runs fail about 50 UI tests, and the count changes every run. Do not treat parallel failures as regressions.
- These 7 tests fail in a single-thread full run because they share global state (for example, the cold start can be claimed once). Each one passes alone. They are known failures, not regressions:
  - `tests::preview_info::wide_preview_pane_keeps_the_name_beside_the_actions`
  - `tests::preview_shelf::dragging_the_preview_edge_resizes_and_saves_it`
  - `tests::quiet_update::an_installer_waits_through_a_shutdown`
  - `tests::startup::a_later_folder_is_not_the_cold_starts_listing`
  - `tests::startup::only_the_process_start_window_is_a_cold_start`
  - `tests::startup::the_cold_start_is_timed_on_the_tab_shown`
  - `tests::views::search_in_this_folder_from_the_menu`
- A regression is a test that fails in the single-thread run, is not in the list above, and still fails when run alone (`-- --exact <name>`).
- To compare with a baseline commit in a `git worktree`, give it its own `CARGO_TARGET_DIR`.
  - The worktrees have the same crate names and versions. A shared target dir mixes their build output and gives false errors (for example, `unresolved import arke_core::path::key`).
  - If that happens, run `cargo clean -p arke-core -p arke-remote -p arke-indexd -p arke-ui -p arke-platform -p arke-app`.
