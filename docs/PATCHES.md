# Patches

How the fork's `main` differs from upstream.

**Upstream base**: [`3255c52`](https://github.com/lzlrd/wsl-hello-sudo/commit/3255c5244edf9ed337e79732539c9077207d3058)

| No. | Status | Change | Reason | Sent upstream |
| --- | --- | --- | --- | --- |
| 1 | In review | Ignore rules, `AGENTS.md`, `CLAUDE.md`, CI on `main` | Fork maintenance | No, fork only |
| 2 | In review | Update all crates | Security and maintenance updates | Not yet |
| 3 | In review | Update GitHub Actions; replace two archived release actions | Unmaintained actions | Not yet |
| 4 | In review | Use `offset_of!` in the binding layout tests | `cargo test` did not compile with current Rust | Not yet |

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
4. The old and new PAM modules were run through `pam_authenticate` with a stand-in for the Windows program. Both returned the same results for a valid signature, a wrong signature, a cancelled prompt, a malformed configuration and a missing key. Real Windows Hello has not been tested yet (T4).
