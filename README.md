# cli_launch_new_terminal_or_tmux_split

# launch_split_term_module

A small, single-file Rust helper module for launching a child process in
one of three ways:

1. In a freshly-opened terminal emulator window.
2. In a new tmux pane created by a vertical split of the current pane.
3. In a new tmux pane created by a horizontal split of the current pane.

A fourth "launch in the same terminal" case is trivial for the calling
application — it just runs the child inline — and is intentionally not
provided here.

---

## Purpose

Applications that want to offer the user a choice between "open this in
a new window," "open this beside the current view (tmux vsplit),"
or "open this below the current view (tmux hsplit)" all need the same
three pieces of platform-specific spawn logic. This module provides
those three functions in one flat file, with consistent error handling,
so that calling applications do not each have to re-implement them.

The module is deliberately small and has one responsibility: spawn a
child process in the requested presentation context. It does not parse
command lines, does not decide what to launch, and does not know
anything about the calling application's domain.

---

## What This Module Is Not

- **Not application-specific.** It has no knowledge of any particular
  caller's flags, modes, or business logic.
- **Not a command-line argument parser.** The caller decides what flags
  to pass to the child; this module forwards them as-is.
- **Not a chooser.** The caller supplies the executable path. A common
  pattern is for the caller to use `std::env::current_exe()` to relaunch
  itself in a different mode, but that policy belongs to the caller.
- **Not a shell.** No shell quoting, no escaping, no `sh -c` wrapping.
  See the argument-encoding policy below for what this implies.

---

## Public API

Three launcher functions plus one error type. All functions return
`Result<(), LaunchSplitTermError>` and never panic.

```rust
pub enum LaunchSplitTermError {
    TmuxSpawnFailed(&'static str),
    TerminalSpawnFailed(&'static str),
    UnsupportedPlatform(&'static str),
}

pub fn launch_in_new_terminal(
    executable_path_str: &str,
    arguments: &[&str],
) -> Result<(), LaunchSplitTermError>;

pub fn launch_in_tmux_vertical_split(
    executable_path_str: &str,
    arguments: &[&str],
) -> Result<(), LaunchSplitTermError>;

pub fn launch_in_tmux_horizontal_split(
    executable_path_str: &str,
    arguments: &[&str],
) -> Result<(), LaunchSplitTermError>;
```

The tmux split-flag-to-function mapping:

- `launch_in_tmux_vertical_split`   → `tmux split-window -v` (panes
  arranged top-to-bottom)
- `launch_in_tmux_horizontal_split` → `tmux split-window -h` (panes
  arranged side-by-side)

This follows tmux's own flag-letter convention.

---

## How to Use It

### 1. Add the file to your project

This is shipped as a single flat file: `launch_split_term_module.rs`.
Drop it into your `src/` directory and declare it as a module:

```rust
// in src/main.rs (or src/lib.rs)
mod launch_split_term_module;
```

No `Cargo.toml` changes are needed. The module uses only the standard
library.

### 2. Call from your application

The typical pattern is: the user requests "open in new terminal" (or
vsplit, or hsplit); your application asks for its own executable path
via `std::env::current_exe()`, builds an argument list expressing the
mode it wants the new process to launch into, and hands both to this
module.

```rust
use std::env;
use launch_split_term_module::{
    launch_in_tmux_vertical_split,
    LaunchSplitTermError,
};

fn relaunch_in_vsplit_example() {
    // Find the path to the currently-running binary.
    let current_exe_path = match env::current_exe() {
        Ok(path) => path,
        Err(io_error) => {
            eprintln!("Cannot determine current executable path: {}", io_error);
            return;
        }
    };

    // Convert to &str per the argument encoding policy (see below).
    let executable_path_str = match current_exe_path.to_str() {
        Some(valid_utf8) => valid_utf8,
        None => {
            eprintln!("Current executable path is not valid UTF-8; cannot launch.");
            return;
        }
    };

    // Build the argument list. These are your application's flags;
    // this module just forwards them.
    let arguments: &[&str] = &[
        "--some-flag",
        "--another-flag", "value",
    ];

    // Hand off to the launcher.
    match launch_in_tmux_vertical_split(executable_path_str, arguments) {
        Ok(()) => {
            // The calling process continues running in its original pane.
            // The new pane is now running the child invocation.
        }
        Err(launch_error) => {
            eprintln!("Launch failed: {}", launch_error);
            // Decide your own fallback policy.
        }
    }
}
```

### 3. Handle the four-mode dispatch in your own code

If your application offers all four launch modes (same terminal, new
terminal, tmux vsplit, tmux hsplit), the dispatch lives in your code,
not this module. A sketch:

```rust
enum LaunchMode { SameTerminal, NewTerminal, TmuxVSplit, TmuxHSplit }

fn dispatch(mode: LaunchMode, exe: &str, args: &[&str]) {
    match mode {
        LaunchMode::SameTerminal => {
            // No launcher needed. Run inline.
            run_in_current_process(args);
        }
        LaunchMode::NewTerminal => {
            if let Err(e) = launch_in_new_terminal(exe, args) {
                eprintln!("{}", e);
            }
        }
        LaunchMode::TmuxVSplit => {
            if let Err(e) = launch_in_tmux_vertical_split(exe, args) {
                eprintln!("{}", e);
            }
        }
        LaunchMode::TmuxHSplit => {
            if let Err(e) = launch_in_tmux_horizontal_split(exe, args) {
                eprintln!("{}", e);
            }
        }
    }
}
```

---

## Platform Matrix for `launch_in_new_terminal`

| target_os                                  | Primary           | Fallback |
|--------------------------------------------|-------------------|----------|
| `linux`, `android`                         | `gnome-terminal`  | `xterm`  |
| `macos`                                    | Terminal.app via `osascript` | (none) |
| `freebsd`, `openbsd`, `netbsd`, `dragonfly`| `xterm`           | (none)   |
| `redox`                                    | `terminal`        | (none)   |
| anything else                              | returns `UnsupportedPlatform` | — |

On Linux/Android, if `gnome-terminal` fails to spawn (not installed,
no DISPLAY, etc.), the module falls back to `xterm` before giving up.

The tmux split functions are platform-independent: they invoke `tmux`,
which behaves the same on every supported OS. They fail with
`TmuxSpawnFailed` if `tmux` is missing or the calling process is not
inside a tmux session.

---

## Argument Encoding Policy

All arguments are `&str` (UTF-8). Callers pass arguments as `&[&str]`.

### In scope

- ASCII flag names (e.g. `--user-name`).
- Short ASCII identifiers (e.g. `bob`).
- Filesystem paths under the caller's control that are valid UTF-8.

### Out of scope

- Non-ASCII or non-UTF-8 arguments.
- Filesystem paths containing bytes that are not valid UTF-8.
- Windows-native UTF-16 path handling.
- Argument values containing whitespace, shell metacharacters, or
  quote characters.

The reason for this scope: the tmux launchers and the macOS branch of
`launch_in_new_terminal` build a single space-separated command string
that is handed to tmux or to AppleScript. No shell quoting is performed.
Argument values containing spaces or quotes would not survive that
process. The argument-encoding policy is what makes the
no-quoting-layer approach safe.

### Caller responsibility for paths

When you have a `PathBuf` to pass as an argument, convert via
`path.to_str()`, which returns `Option<&str>`. If the path contains
non-UTF-8 bytes (legal but rare on Unix filesystems), handle the
`None` case at your call site — do not call into this module with a
silently-corrupted path.

---

## Error Handling

Every public function returns `Result<(), LaunchSplitTermError>`. No
public function panics. The error type carries only a short
`&'static str` tag identifying the originating function:

- `LNT:` — `launch_in_new_terminal`
- `LTV:` — `launch_in_tmux_vertical_split`
- `LTH:` — `launch_in_tmux_horizontal_split`

Error messages contain **no caller-supplied data** — no paths, no
arguments, no environment information. This is deliberate: a release
build cannot leak that information through the error path of this
module. If you want richer diagnostics during development, debug
builds emit `#[cfg(debug_assertions)] eprintln!` traces; those are
stripped from release builds automatically.

The caller decides how to react to a launch failure (fall back to
in-process behavior, advise the user, retry, exit, etc.). This module
never makes that decision on the caller's behalf.

### A note on success semantics

For the tmux launchers, `Ok(())` means tmux itself was successfully
spawned, not that the inner executable inside the new pane is healthy.
tmux is responsible for starting the inner command; any failure inside
that new pane will surface in the new pane, not as an error from this
function. The same applies to terminal-emulator launches.

---

## Design Factors

### Why `&str` rather than `&Path` or `&OsStr`

`&[&str]` is the simplest call site for ASCII flag literals
(`&["--user-name", "bob"]`) and converts to `&OsStr` at zero cost when
passed to `std::process::Command::arg`. Using `&Path` or `&OsStr`
would push lossy conversion into the module, where the module has no
context to produce a meaningful error. Keeping the conversion at the
caller's boundary keeps the responsibility where the information is.

### Why no shell quoting

The tmux launchers and the macOS branch must hand a single command
string to tmux (or to AppleScript's `do script`). Adding a shell
quoting layer would either be incomplete (and therefore worse than
nothing) or would require pulling in shell-escape logic that is a
maintenance burden out of proportion to the scope of this module.
The argument-encoding policy avoids the need for quoting entirely by
constraining what callers may pass.

### Why three separate functions instead of one with an enum

Three functions make the calling code read clearly at the call site,
and each function's documentation can describe its specific behavior
(prerequisites, platform matrix, success semantics) without
conditional prose. Callers who do want enum-driven dispatch can
trivially build that on top, as shown in the sketch above.

### Why no demo binary

A standalone demo would need a second binary to launch *into*. The
module is meant to be embedded in an application that already has
something meaningful to launch, so a contrived demo would add files
without adding clarity. Cargo tests (see below) cover the pure
string-assembly logic without spawning real processes.

### Why no third-party crates

The module uses only the standard library. There is no surface area
that benefits from a third-party crate, and avoiding dependencies
keeps the module trivially droppable into any project regardless of
that project's dependency policy.

---

## Production-Rule Adherence

- No `unsafe`.
- No `unwrap` / `expect` / `panic!` / `assert!` outside of
  `#[cfg(test)]`.
- No third-party crates; standard library only.
- No heap-allocated error payloads carrying caller data; all error
  tags are `&'static str`.
- `#[cfg(debug_assertions)]` diagnostic prints are stripped from
  release builds, so they do not leak data in production binaries.
- Bounded use of `format!` and `String` for building command strings,
  consistent with the module's scope.
- Every `Command::spawn()` result is matched and converted to a
  `Result` return; no spawn results are dropped or ignored.

---

## Tests

The `#[cfg(test)] mod tests` block exercises the pure string-assembly
helper that builds the tmux inner command, and the `Display` output
of each error variant. The tests deliberately do not spawn real
processes — that would be non-hermetic (depends on the host having
tmux/gnome-terminal/osascript installed and on the right state),
non-portable across CI runners, and slow.

Run with:

```sh
cargo test
```

or, to confirm release-mode behavior:

```sh
cargo test --release
```

---

## File Layout

This module is intentionally one flat file: `launch_split_term_module.rs`.
There are no submodules. Everything — the error type, the three
public functions, the internal command-string helper, and the test
module — lives in that one file.

---

## License

(Choose and add a license appropriate for your project.)

#### Readme constructed with help from Claude-ai
