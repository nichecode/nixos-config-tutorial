# Lesson 03: Build Without Installing Globally

Nix builds immutable results in `/nix/store`. Different versions can coexist;
building one package does not overwrite the operating system.

## Run, then build

```console
nix run nixpkgs#hello
nix build nixpkgs#hello
ls -l result
readlink -f result
./result/bin/hello
```

The `result` in your repository is only a symlink to a store path, so the
template's `.gitignore` excludes it.

These commands use the current `nixpkgs` registry entry. That is convenient for
exploration, but it has not yet pinned the exact source revision in your
repository. The next lesson fixes that.

## Investigate

Run:

```console
nix path-info ./result
nix-store --query --references ./result
git status --short
```

Ask yourself:

- Why did the package not appear in `/usr/bin`?
- Why should `result` not be committed?
- What information would another computer need to reproduce the build later?

No commit is required unless you wrote notes. Remove the `result` symlink with
`unlink result` when finished; this does not delete the store object.

## Completion checklist

- [ ] I ran and built GNU Hello with Nix.
- [ ] I found the immutable store path behind `result`.
- [ ] I can explain why `result` is ignored by Git.
- [ ] I can explain why this unpinned registry build is only an experiment.
- [ ] I ticked Lesson 03 in [PROGRESS.md](../PROGRESS.md).

Next: [Lesson 04](04-first-flake.md).
