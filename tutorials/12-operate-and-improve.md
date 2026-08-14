# Lesson 12: Operate and Improve the System

Once installed, use the same calm loop for every change:

1. make one understandable edit;
2. format and inspect it;
3. evaluate and build;
4. test it temporarily when possible;
5. switch only after the test works;
6. commit the reason and push the history.

## The normal loop

```console
nix fmt
git diff
nix flake check
sudo nixos-rebuild test --flake .#dell-laptop
sudo nixos-rebuild switch --flake .#dell-laptop
git add THE-FILES-YOU-CHANGED
git diff --staged
git commit -m "feat: explain the actual change"
git push
```

`test` activates the new system without making it the default boot generation.
`switch` activates it and makes it the default. Both are amber actions: inspect
the build first and know how to get back.

## Rollback is part of the design

If a test activation is bad, reboot to return to the previous default. If a
switched generation is bad, select an older generation from the boot menu, or
use the rollback procedure in the current NixOS manual. Do not garbage-collect
old generations until you are sure they are no longer needed for recovery.

## Update deliberately

```console
nix flake update
git diff flake.lock
nix flake check
```

An update is a real code change. Read the lock-file diff, build it, test it, and
commit it separately so it is easy to identify or revert.

## Grow the repository from real needs

Create modules when a concern has a clear name—desktop, audio, development,
gaming—not merely to make files shorter. Keep the host entrypoint responsible
for importing the exact pieces used by that laptop.

Your next lessons should come from your own questions in `MY_SYSTEM.md`:
encrypted secrets, home-manager, automated checks, another machine, or writing
your first NixOS module option. Research each one from primary documentation and
add the explanation to your repository before adding the machinery.

You now have the more important skill: a repeatable way to learn and change the
system without surrendering ownership of it.

## Completion checklist

- [ ] I can explain the difference between build, test, and switch.
- [ ] I know how to select or restore an older generation.
- [ ] I update inputs as a separate, reviewed change.
- [ ] I preserve useful recovery generations.
- [ ] I can decide whether a concern deserves its own module.
- [ ] I recorded my next personal learning goal in `MY_SYSTEM.md`.
- [ ] I completed the course section in [PROGRESS.md](../PROGRESS.md).
