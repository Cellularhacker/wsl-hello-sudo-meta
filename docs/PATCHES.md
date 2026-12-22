# Patches

How the fork's `main` differs from upstream.

**Upstream base**: [`3255c52`](https://github.com/lzlrd/wsl-hello-sudo/commit/3255c5244edf9ed337e79732539c9077207d3058)

| No. | Status | Change | Reason | Sent upstream |
| --- | --- | --- | --- | --- |
| 1 | Merged in [`0465a73`](https://github.com/Cellularhacker/wsl-hello-sudo/commit/0465a731961ceb0160fe3fb3fa80596762b324f1) | Ignore rules, `AGENTS.md`, `CLAUDE.md`, CI on `main`, read-only default workflow token | Fork maintenance | No, fork only |
| 2 | Merged in [`022315c`](https://github.com/Cellularhacker/wsl-hello-sudo/commit/022315c68217cc1b47f1659ffa06614e6b710c96) | Update all crates | Security and maintenance updates | Not yet |
| 3 | Merged in [`022315c`](https://github.com/Cellularhacker/wsl-hello-sudo/commit/022315c68217cc1b47f1659ffa06614e6b710c96) | Update GitHub Actions; replace two archived release actions | Unmaintained actions | Not yet |
| 4 | Merged in [`022315c`](https://github.com/Cellularhacker/wsl-hello-sudo/commit/022315c68217cc1b47f1659ffa06614e6b710c96) | Use `offset_of!` in the binding layout tests | `cargo test` did not compile with current Rust | Not yet |
| 5 | Merged in [`67e1530`](https://github.com/Cellularhacker/wsl-hello-sudo/commit/67e15307d1a95ef9d771bfc8c37b14cd5afe5dbc) | Clean up on every error path, use the C calling convention, avoid panics, run unit tests in CI | A temporary file stayed in `/tmp` after some errors; a panic could stop the password fallback | Not yet |

## Notes on the crate update

| No. | Crate | From | To |
| --- | --- | --- | --- |
| 1 | `openssl` | 0.10.75 | 0.10.83 |
| 2 | Bundled OpenSSL | 3.5.5 | 4.1.0 |
| 3 | `libc` | 0.2.182 | 0.2.192 |
| 4 | `toml` | 0.4.10 | 1.2.3 |
| 5 | `uuid` | 0.5.1 | 1.29.3 |
| 6 | `windows` | 0.39.0 | 0.101.0 |

1. The build now needs Rust 1.89 or later, because of `uuid`.
2. In current `toml`, parsing into `Value` reads a single value. The configuration file is therefore parsed as a `Table`, with a unit test.
3. `windows` renamed the blocking call on asynchronous operations from `get` to `join`, and `FindWindowW` now returns a `Result`.
4. The old and new PAM modules were run through `pam_authenticate` with a stand-in for the Windows program. Both returned the same results for a valid signature, a wrong signature, a cancelled prompt, a malformed configuration and a missing key. A build with these updates also passed registration, approval and cancellation with real Windows Hello through `su` (T4).
