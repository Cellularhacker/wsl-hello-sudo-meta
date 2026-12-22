# Upstream sync

## Branches

1. `upstream/master`: lzlrd/wsl-hello-sudo. Read only.
2. `origin/master`: an exact mirror of `upstream/master`. No commits of our own.
3. `origin/main`: the fork's patches, and the default branch.

## One-time setup

```sh
git clone git@github.com:Cellularhacker/wsl-hello-sudo.git
cd wsl-hello-sudo
git remote add upstream https://github.com/lzlrd/wsl-hello-sudo.git
git remote set-url --push upstream DISABLED
```

## Taking in upstream changes

`main` requires a linear history and signed commits, so merge commits cannot be used. Apply the upstream difference as one change and squash-merge the pull request.

```sh
git fetch upstream
git push origin upstream/master:master      # must be a fast-forward; never force

BASE=<upstream base recorded in PATCHES.md>
git log --oneline "$BASE..upstream/master"  # review what is coming in
git switch -c "sync/upstream-$(git rev-parse --short upstream/master)" origin/main
git diff --binary "$BASE" upstream/master | git apply --3way --index
```

Resolve conflicts, run the checks in the fork's `AGENTS.md`, and commit with the new upstream commit ID in the message. After the merge, update the base in [PATCHES.md](PATCHES.md).

If the `master` push is not a fast-forward, upstream rewrote its history. Stop and review it before doing anything else.

## Sending a patch upstream

```sh
git switch -c fix/<topic> upstream/master
git cherry-pick <commit>
```

Send only the change itself. Fork-only files must not appear in the difference.
