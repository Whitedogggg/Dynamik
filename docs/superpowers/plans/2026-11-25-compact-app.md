# Compact the app in place (option A) Implementation Plan

> **For agentic workers:** executed natively in this session (per /ff-global: no subagents edit code). Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make `app/src` shorter and easier to read without changing anything the user sees or anything stored on disk.

**Architecture:** Five independent clean-ups, each behaviour-preserving, each verified by the full test suite plus a screenshot comparison, and each committed and pushed on its own. No new dependencies, no new features, no split of `main.rs` into files (that is option B, later if wanted).

**Tech Stack:** Rust 2021, eframe/egui 0.31, windows 0.58, windows-sys 0.59 (unchanged).

**Spec:** this header. User request: "ní sử dụng skill ponytail để viết lại app cho gọn nhé, lập plan giúp tôi", then chose "A" (compact in place) from the three options offered on 2026-11-25.

## Outcome (2026-11-25)

- Task 0 done: baseline 50 tests passed / 6 ignored; 21 screenshots; clippy 14 warnings + 1 error.
- Task 1 done (`fca141c`): one list for settings keys, 4 guard tests; 54 tests pass.
- Task 2 skipped: on reading, no JSON code is duplicated (`online.rs` already reuses `media.rs`'s readers; `json_str` writes JSON). Moving it would add a file and save nothing.
- Task 3 done (`08f107c`): `pick()` and `place_names()`; 6 repeated blocks become one-line calls.
- Task 4 done for `tick` only (`5b346a3`): split into 9 named steps, two duplicates removed. `draw_popup`, `page_settings`, `update` left as they are: each is already a flat match / list of cards with no duplication, so splitting would only add lines.
- Task 5 done (`15ae34f`): clippy 15 → 4 style-only warnings, no error.
- Lines: 8,689 → 8,729 (+40). Tests added +62 and the `tick` split +24; the rest of the code is ~46 lines shorter. The 300-500 line estimate was wrong: the code had little real duplication.

## Impact analysis

1. **Request:** compact the app with Ponytail rules; option A.
2. **Code (measured at `7b5d7fa`, tree clean):** 11 files, ~8,700 lines; `main.rs` 4,613 lines / 168 fns. Hotspots:
   - `data.rs:197-268` `Settings::from_text` reads 59 keys; `data.rs:278-347` `Settings::save` writes 68 lines by hand. Same key list twice.
   - JSON helpers in two files: `media.rs:420` `json_number`, `media.rs:437` `json_string`, `online.rs:87` `json_str`. Callers: `media.rs:411,412,486`, `online.rs:43,44,79,150-164,274`.
   - Long functions in `main.rs`: `tick` 255 lines (`:649`), `update` 254 (`:3021`), `page_settings` 250 (`:2767`), `draw_popup` 210 (`:1302`).
   - Small repeat: the Snooze/Later picker written twice (`main.rs:2812-2815`, `:2820-2823`).
3. **Data:** `%LOCALAPPDATA%\MyNotch\settings.txt` (`key=value` lines) must read and write exactly as today. `water.txt` is not written by `Settings::save` and is not touched.
4. **Permissions / secrets:** none changed. `gemini.key` / `calendar.key` (DPAPI) are not touched.
5. **Contracts:** nothing public outside the crate; settings file format unchanged; screenshot command-line flags unchanged.
6. **Verification:** `cargo test --release` (all non-ignored tests pass, count not lower than baseline); screenshots of every page and pop-up match the baseline except the live clock/date text; `git diff --stat` shows a net line decrease per task.
7. **Not verified yet:** line savings are estimates (~300-500 lines in total); `cargo clippy` has never been run on this repo, so Task 5's size is unknown until Task 0.

## Global Constraints

- Behaviour, look and stored data stay identical; any visible difference is a bug in the task, not a choice.
- No new crates, no version bumps, no feature flags.
- Keep existing comments that cite the original's addresses (`0x1400…`) next to the code they describe.
- Default settings are `Settings::from_text("", "")` (there is no `Default` impl; keep it that way).
- Commit messages in English, no ✔️, no AI attribution; commit and push to `main` after each task, only once its checks pass (user's standing instruction).
- Do not build or package `dist/`; the release build is only for tests and screenshots.
- Tests and screenshots write only under a sandbox `LOCALAPPDATA`, never the user's real data.

## Review Focus

1. A `settings.txt` from an older version with keys missing → those settings take their defaults (Task 1 test `older_settings_files_fill_defaults`).
2. Out-of-range values (`size=9`, `battery_low=17`, `language=99`, `prayer_asr=5`) → clamped/filtered exactly as today (Task 1 test `bad_values_fall_back_like_before`).
3. `widget_my_name` containing a newline → saved on one line (Task 1 test `settings_round_trip`).
4. `prayer_adj` stored with the +10 offset (`prayer_adj_subuh=10` means 0) → same encoding (Task 1 test `settings_text_is_unchanged`).
5. A pop-up or page whose drawing moved into a new method draws in the same order → Task 4 screenshot comparison of every pop-up kind.

---

### Task 0: Baseline

**Files:** none changed.

- [ ] **Step 1:** Record `git rev-parse --short HEAD`, `git status --short`, and line counts of `app/src/*.rs`.
- [ ] **Step 2:** Run `cargo test --release` in `app/`. Expected: all non-ignored tests pass; note the count.
- [ ] **Step 3:** With a sandbox `LOCALAPPDATA`, take baseline screenshots into `%CLAUDE_JOB_DIR%\tmp\before\`: `--screenshot <file> --page N --demo` for every page, `--resting`, `--settings`, `--ask --demo`, `--clips`, and `--popup` for `welcome taken notice notice-long notice-logo song bluetooth brightness`.
- [ ] **Step 4:** Run `cargo clippy --release` and save the warning list for Task 5.

### Task 1: One list for the settings keys

**Files:**
- Modify: `app/src/data.rs:197-347` (`from_text`, `save`) and its test module

**Interfaces:**
- Produces: `Settings::to_text(&self) -> String` (the exact text `save` writes today); `save` becomes `write("settings.txt", &self.to_text())`.

- [ ] **Step 1: First extract `to_text` from today's `save` body unchanged, then write the guard tests against it**

```rust
#[test]
fn settings_text_is_unchanged() {
    // GOLDEN: the sorted lines of Settings::from_text("", "").to_text(), pasted from the output before the refactor.
    let mut lines: Vec<String> = Settings::from_text("", "").to_text().lines().map(String::from).collect();
    lines.sort();
    assert_eq!(lines, GOLDEN_DEFAULT_LINES);
}

#[test]
fn settings_round_trip() {
    let mut s = Settings::from_text("", "");
    s.size = 2; s.battery_low = 30; s.prayer_adj = [-3, 0, 4, 0, 10];
    s.widget_my_name = "Sinh\nnhật".into(); s.pages_hidden = vec![1];
    let back = Settings::from_text(&s.to_text(), "");
    assert_eq!(back.widget_my_name, "Sinh nhật");
    s.widget_my_name = "Sinh nhật".into();
    assert!(back == s);
}

#[test]
fn older_settings_files_fill_defaults() {
    let mut want = Settings::from_text("", "");
    want.size = 1;
    assert!(Settings::from_text("size=1", "") == want);
}

#[test]
fn bad_values_fall_back_like_before() {
    let s = Settings::from_text("size=9\nbattery_low=17\nlanguage=99\nprayer_asr=5", "");
    assert_eq!((s.size, s.battery_low, s.prayer_asr), (3, 20, 0));
    assert!(s.language < crate::i18n::NAMES.len());
}
```

`GOLDEN_DEFAULT_LINES` is a `const [&str; N]` pasted from the real output of the current code. The water fields are read from the second argument, so both sides of `settings_round_trip` use `""` for it and compare equal.

- [ ] **Step 2:** Run `cargo test --release settings` in `app/`. Expected: PASS on the current code (these pin today's behaviour).
- [ ] **Step 3: Replace the twin lists with one macro table in `data.rs`**

A `macro_rules! simple_settings` lists each simple field once as `field: "key" = default` with an optional `=> |v| fixup` for today's clamps and filters (`size .min(3)`, `status_ring .min(2)`, `battery_low` / `water_snooze` / `prayer_asr` / `language` filters, `clipboard_max .clamp(..)`, prayer city/method mins, lat/lon clamps). It expands into the `get(&m, ...)` reads in `from_text` and the `format!("key={}")` lines in `to_text`. Written by hand outside the table: the `water.txt` fields, `weather_city` (falls back to `prayer_city`), `prayer_adj` (+10 offset), `widget_my_name` / `widget_my_date` (strings: newline replaced / trimmed), `page_order` / `pages_hidden` (`ids` / `join`), and the `until` clamp.

- [ ] **Step 4:** Run `cargo test --release` in `app/`. Expected: all pass, including the four new tests.
- [ ] **Step 5:** Screenshot `--settings` and the Water page; compare with the baseline (only clock text may differ).
- [ ] **Step 6:** Commit and push: `Settings: read and write every key from one list`.

### Task 2: One home for the JSON helpers

**Files:**
- Create: `app/src/json.rs`
- Modify: `app/src/media.rs:411,412,420-460,486`, `app/src/online.rs:43,44,79,87-101,150-164,274`, `app/src/main.rs` (`mod json;`)

**Interfaces:**
- Produces: `json::string(body: &str, key: &str) -> Option<String>`, `json::number(body: &str, key: &str) -> Option<f64>`, `json::quote(s: &str) -> String`: the three current functions moved and renamed, bodies unchanged.

- [ ] **Step 1:** Move the `json_str` assertion from `online.rs:274` into `json.rs` as `#[test] fn quote_escapes()`, and add `#[test] fn string_and_number_read_values()` asserting `json::string(r#"{"a":"x\"y\nzé"}"#, "a") == Some("x\"y\nzé".into())` and `json::number(r#"{"n": -1.5}"#, "n") == Some(-1.5)`.
- [ ] **Step 2:** Move the three functions, update every caller listed above, delete the old definitions.
- [ ] **Step 3:** Run `cargo test --release` in `app/`. Expected: all pass (`lyrics_parse`, `reads_the_first_forecast_step`, `reads_gemini_answers` cover the callers).
- [ ] **Step 4:** Commit and push: `Move the JSON helpers into one module`.

### Task 3: Small repeats in the Settings page

**Files:**
- Modify: `app/src/main.rs:2812-2823` and the helper area next to `combo`

**Interfaces:**
- Produces: `fn snooze_combo(ui: &mut egui::Ui, label: &str, minutes: &mut u32)`: the `SNOOZES` position / `combo` / write-back pattern used twice.

- [ ] **Step 1:** Add `snooze_combo`; use it for "\"Snooze\" waits" and "\"Later\" waits". While in `page_settings`, fold any other pattern repeated 3+ times into an existing helper (`row`, `switch_row`, `combo`, `number`); add no helper for a pattern seen fewer than 3 times.
- [ ] **Step 2:** Run `cargo test --release`; screenshot `--settings` and compare with the baseline.
- [ ] **Step 3:** Commit and push: `Settings page: share the snooze picker`.

### Task 4: Break up the four longest functions

**Files:**
- Modify: `app/src/main.rs`: `tick` (`:649`), `update` (`:3021`), `draw_popup` (`:1302`), `page_settings` (`:2767`)

**Interfaces (all private `impl App` methods, called in the same order as the code they replace):**
- From `tick`: `tick_pomodoro_day`, `tick_water`, `tick_tasks`, `tick_calendar`, `tick_prayer`, `tick_media_resume`, `tick_indicators`, `tick_popups`, one per comment-headed block at `:656, :694, :724, :753, :774, :808, :820, :865-881`.
- From `update`: `sync_tray_switches` (`:3028`), `fetch_weather_if_shown` (`:3047`), `keep_found_location` (`:3052`), `tell_taken_shortcut` (`:3067`), `keep_page_valid` (`:3089`).
- From `page_settings`: one `settings_<card>` function per `card(ui, "…")` block (General, Pomodoro, Water reminders, To-do reminders, Prayer times, Shelf, Popups, and the rest in order).
- From `draw_popup`: one method per pop-up family whose `match` arm is longer than 30 lines.

- [ ] **Step 1:** Extract the methods above without editing their bodies beyond passing what they read (prefer `&mut self`; pass `now` / `ui` / `rect` as parameters). Remove duplicate code the split exposes (identical lines in two arms); that is where the line savings come from.
- [ ] **Step 2:** Run `cargo test --release`. Expected: all pass.
- [ ] **Step 3:** Retake every baseline screenshot and compare one by one (Review Focus 5). Expected: identical apart from the live clock/date.
- [ ] **Step 4:** Commit and push: `Split the four longest functions into named steps`.

### Task 5: Clippy clean-ups that remove code

**Files:** whichever Task 0 Step 4 lists.

- [ ] **Step 1:** Apply only suggestions that shorten or simplify code (redundant clones/closures, needless returns, manual `map`/`filter` patterns). Skip style-only lints and anything touching `unsafe` Win32 calls.
- [ ] **Step 2:** Run `cargo test --release` and `cargo clippy --release` again. Expected: tests pass; fewer warnings than the baseline.
- [ ] **Step 3:** Commit and push: `Apply clippy simplifications`.

### Task 6: Wrap up

- [ ] **Step 1:** Report line counts before/after per file and the test count.
- [ ] **Step 2:** Run `graphify update .` (a file was added).
- [ ] **Step 3:** Offer option B (split `main.rs` into files) as a separate plan, only if the user wants it.
