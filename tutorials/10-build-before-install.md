# Lesson 10: Build Before You Install

A successful evaluation catches option and type mistakes. A successful build
also proves that Nix can construct the system closure. Neither one proves that
Wi-Fi, suspend, graphics, or every peripheral works on the physical laptop.

## Prerequisite: describe the reviewed storage plan

The complete build is intentionally blocked until NixOS has a root filesystem
and bootloader. With the second human reviewer from Lesson 08, translate the
accepted `INSTALL_PLAN.md` into either:

- a machine-specific Disko module; or
- explicit filesystem and bootloader options matching the planned labels and
  UEFI layout.

Keep it beside the Dell host and import it there. Do not copy a device path or
layout from this course: the module must describe the reviewed target. Writing
and evaluating the module does not partition a disk. Running a Disko or install
command would be a separate red action reserved for the installation runbook.

If the build reports that the root filesystem or bootloader is missing, stop
and finish this prerequisite. Do not add fake values merely to make the check
green.

## Add a standard check

In the flake outputs, expose the NixOS system build as a check:

```nix
checks.${system}.nixos-dell-laptop =
  nixosConfigurations.dell-laptop.config.system.build.toplevel;
```

Because this refers to `nixosConfigurations` in the same output set, you may
need to change the output set from `{` to `rec {`. Ask your tutor to explain
recursive attribute sets before making that change.

## Run the evidence ladder

```console
nix flake show
nix flake check
nix build .#nixosConfigurations.dell-laptop.config.system.build.toplevel
```

Then inspect the evaluated facts that matter:

```console
nix eval .#nixosConfigurations.dell-laptop.config.networking.hostName
nix eval .#nixosConfigurations.dell-laptop.config.users.users --apply builtins.attrNames
```

Record the successful commands and date in `INSTALL_PLAN.md`. If a command
fails, use the [error investigation prompt](../prompts/explain-an-error.md) and
solve one cause at a time.

## Review the whole change

```console
git status
git diff
nix fmt -- --check flake.nix hosts modules
```

Do not install merely because the build is green. The storage and recovery plan
still controls that decision.

## Completion checklist

- [ ] I understand why the recursive output set is needed here.
- [ ] `nix flake show` exposes the expected interface.
- [ ] `nix flake check` and the complete system build pass.
- [ ] I evaluated the hostname and user names from the actual configuration.
- [ ] I recorded the checks without claiming they prove untested hardware.
- [ ] I ticked Lesson 10 in [PROGRESS.md](../PROGRESS.md).

Next: [Lesson 11](11-install-gate.md).
