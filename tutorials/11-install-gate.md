# Lesson 11: The Installation Gate

This lesson intentionally contains **no generic install command**. A command
that is correct for one Dell can erase the wrong device or destroy a dual-boot
layout on another.

You are ready to write the machine-specific installation runbook only when all
of these are true:

- the exact Dell model and firmware mode are recorded;
- full-disk versus dual-boot is decided;
- a backup exists and a restore has been tested;
- the target device is identified from a fresh `lsblk`;
- unrelated storage is unplugged;
- the Disko configuration, if used, matches the reviewed layout;
- the target filesystems will be mounted under `/mnt` before generating and
  reviewing `hardware-configuration.nix`;
- `nix flake check` and the system build pass;
- the installer USB boots and has working keyboard, display, storage, and
  networking;
- there is another device available to read recovery instructions;
- a second human has reviewed the target disk and recovery plan.

## Write the real runbook together

At this point, open an issue in **your private repository** titled “Dell install
runbook”. Include sanitized hardware facts and the chosen layout—never secrets or
serial numbers. Work with your reviewer to write exact steps from the current
[NixOS installation manual](https://nixos.org/manual/nixos/stable/#sec-installation)
and, if chosen, the current [Disko documentation](https://github.com/nix-community/disko).

The runbook must contain pause points before any partition, format, or install
action. Immediately before a destructive step, compare its device argument to a
fresh inventory and say aloud which data it will erase.

After installation, set the user's password interactively; do not record it in
the runbook. Keep the installer USB until the installed system has booted,
networked, and survived a reboot.

This gate is a feature of the course: the final installation procedure should
be personal to the real laptop, not a dangerous copy-and-paste recipe.

## Completion checklist

- [ ] Every readiness condition above is true, not merely planned.
- [ ] The runbook is specific to the actual Dell and current NixOS manual.
- [ ] It contains explicit pause points before destructive actions.
- [ ] A second human verified the target disk and recovery route.
- [ ] I know which details must remain outside Git and AI chats.
- [ ] I ticked Lesson 11 and the red-action gate in
  [PROGRESS.md](../PROGRESS.md).

After the reviewed installation, return to the
[development-workstation verification](verify-development-workstation.md), then
continue to
[Lesson 12](12-operate-and-improve.md).
