# Logging

How logging is set up, where logs go, and the rules for adding log lines. Paths are relative to
`frontend/src-tauri/src/` unless they start with `frontend/`.

## How it works

Set up in `run()` in `lib.rs` with `tauri-plugin-log`:

| Build | `app_lib` level | Other crates | Destination | Rotation |
|---|---|---|---|---|
| Dev | `debug` | `info` | Terminal running `pnpm run tauri:dev`, and `logs-dev/` | 10 MB per file, 10 kept |
| Release | `info` | `warn` | `logs/` | 10 MB per file, 5 kept |

- The folders are inside the app data folder ([data-storage.md](../architecture/data-storage.md)).
  If it cannot be written, logs go to stdout (dev) or stderr (release) instead.
- For `debug` logs in a release build, start it with `MEETILY_DEBUG_LOG=1`:
  `MEETILY_DEBUG_LOG=1 /Applications/meetily.app/Contents/MacOS/meetily`.
- `RUST_LOG` has no effect. Scripts that take a log level (`clean_run.sh debug`) only set `RUST_LOG`.
- `analytics/analytics.rs` and a few other files still use `println!`/`eprintln!`, which bypass the
  log files (TD-17).
- Frontend `console.*` output appears only in the developer tools of a dev build
  ([testing.md](testing.md#debugging)).

## Rules

1. **Use the `log` macros** (`log::info!`, `log::warn!`, `log::error!`, ...). Several modules alias
   them as `log_info!`, `log_error!` (`use log::{info as log_info, ...}`). No `println!`/`dbg!` in
   app code (some remain; TD-17).
2. **Never block or log per item in the audio hot path** (capture callbacks, `audio/pipeline.rs`,
   transcription workers):
   - Use `perf_debug!` / `perf_trace!` (defined at the top of `lib.rs`, usable in any module).
     They compile to nothing in release builds.
   - Count per-chunk events and log one summary, like `emit_log_summary` in `audio/pipeline.rs`
     (every 60 seconds and at the end) and the final summary in `audio/transcription/worker.rs`.
   - Rate-limit anything that can repeat per chunk, e.g. log every 100th occurrence:
     ```rust
     if error_count % 100 == 1 {
         log::warn!("Frequent warning (showing every 100th): {}", warning);
     }
     ```
3. **Errors use plain `log::error!`**, never a macro that is compiled out.
4. **Privacy:** never log transcript text, summaries, notes, audio content, meeting titles or API
   keys at any level. Logs are written to files, and users share them in bug reports.
5. Keep `info` for state changes (recording started/stopped, model loaded, device switched), one
   line per event.
