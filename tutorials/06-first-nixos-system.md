# Lesson 06: Describe a NixOS System

A NixOS module is a function that returns configuration options. A host
entrypoint owns facts and imports that belong to one physical machine.

## Create the host module

Create `hosts/dell-laptop/default.nix`:

```nix
{ pkgs, ... }:
{
  networking.hostName = "dell-laptop";
  networking.networkmanager.enable = true;

  time.timeZone = "Europe/London";

  users.users.student = {
    isNormalUser = true;
    extraGroups = [ "networkmanager" "wheel" ];
  };

  environment.systemPackages = with pkgs; [
    git
    ripgrep
  ];

  system.stateVersion = "26.05";
}
```

Change the username and time zone to deliberate choices. The state version is
not the installed NixOS version: it protects compatibility defaults and should
not be casually increased after installation.

This module deliberately does not contain a plaintext password.

## Add the host output

Alongside `packages`, `devShells`, and `formatter` in `flake.nix`, add:

```nix
nixosConfigurations.dell-laptop = nixpkgs.lib.nixosSystem {
  inherit system;
  modules = [ ./hosts/dell-laptop ];
};
```

## Evaluate the first options

```console
nix eval .#nixosConfigurations.dell-laptop.config.networking.hostName
nix eval .#nixosConfigurations.dell-laptop.config.system.stateVersion
nix eval .#nixosConfigurations.dell-laptop.config.users.users.student.isNormalUser
```

Do not build the complete system yet. NixOS 26.05 correctly rejects a system
without a declared root filesystem and bootloader. Later lessons gather the
machine facts, review the storage plan, and translate that plan into Nix before
the first complete build. Do not silence those assertions with invented device
values.

## Checkpoint

```console
git add flake.nix hosts/dell-laptop/default.nix
git diff --staged
git commit -m "feat: describe the first NixOS host"
```

## Completion checklist

- [ ] I chose the hostname, username, and time zone deliberately.
- [ ] I did not put a plaintext password in the module.
- [ ] Both evaluation commands return the values I expect.
- [ ] The hostname, state version, and user options evaluate as expected.
- [ ] I understand why the complete system must not build yet.
- [ ] I inspected and committed the host entrypoint.
- [ ] I ticked Lesson 06 in [PROGRESS.md](../PROGRESS.md).

Next: [Lesson 07](07-learn-your-hardware.md).
