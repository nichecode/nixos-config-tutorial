# Lesson 09: Choose the Desktop and User Experience

Now choose what the laptop feels like to use. Make choices in small modules so
each concern remains readable.

## Desktop experiment

Pick **one** starting desktop. Create `modules/desktop.nix` with one of these
combinations.

GNOME:

```nix
{ ... }:
{
  services.xserver.enable = true;
  services.displayManager.gdm.enable = true;
  services.desktopManager.gnome.enable = true;
}
```

Plasma:

```nix
{ ... }:
{
  services.xserver.enable = true;
  services.displayManager.sddm.enable = true;
  services.desktopManager.plasma6.enable = true;
}
```

Import it from `hosts/dell-laptop/default.nix`:

```nix
imports = [
  ../../modules/desktop.nix
];
```

Confirm current option names with the
[NixOS options search](https://search.nixos.org/options) rather than trusting an
old blog post.

## Make the account usable without storing a password

Keep the chosen normal user and wheel membership in Nix. During the reviewed
installation, set the initial password interactively from the installer. Never
put a plaintext password or password hash copied from a real account in Git or
an AI prompt.

Add only a few programs you can justify. For each package, decide whether it is:

- a machine-wide tool in `environment.systemPackages`;
- a project-only tool in `devShells`; or
- a later per-user concern.

## Checkpoint

Evaluate the option for the desktop you chose, inspect, then commit:

```console
# Run one of these, not both:
nix eval .#nixosConfigurations.dell-laptop.config.services.desktopManager.gnome.enable
nix eval .#nixosConfigurations.dell-laptop.config.services.desktopManager.plasma6.enable

git diff
git add modules/desktop.nix hosts/dell-laptop/default.nix
git commit -m "feat: add the laptop desktop"
```

The chosen evaluation should return `true`. The complete system build remains
blocked until Lesson 10 adds the reviewed root-filesystem and bootloader plan.

## Completion checklist

- [ ] I chose one starting desktop and can explain why.
- [ ] I verified the current NixOS option names.
- [ ] I classified each added package by where it belongs.
- [ ] The chosen desktop option evaluates to `true`.
- [ ] I inspected and committed the change.
- [ ] I ticked Lesson 09 in [PROGRESS.md](../PROGRESS.md).

Next: declare the [development workstation](development-workstation.md), then
continue to [Lesson 10](10-build-before-install.md).
