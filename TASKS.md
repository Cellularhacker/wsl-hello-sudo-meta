# Tasks

**Next task ID**: T9

| ID | Status | Task | Notes |
| --- | --- | --- | --- |
| T1 | ✅ Done | Ignore rules, instructions and documents in both repositories | |
| T2 | ✅ Done | Make `main` the fork's default branch and keep `master` as an upstream mirror | |
| T3 | ✅ Done | Update all crates and GitHub Actions | See [PATCHES](docs/PATCHES.md) |
| T4 | ⏳ Waiting | Test T3 with real Windows Hello: register, approve, cancel | Needs a person at a Windows device. T3 was merged before this test |
| T5 | 🔄 In progress | Review the PAM module's error handling and C interface | First fixes merged, see [PATCHES](docs/PATCHES.md) |
| T6 | 📋 Backlog | Choose version numbers that do not collide with upstream tags | Upstream uses `v3.0.0` |
| T7 | 📋 Backlog | Make the release job work with protected `main` | It currently pushes a commit directly |
| T8 | 📋 Backlog | Point the install instructions at this fork's releases | They download the original project's build; depends on T6 |
