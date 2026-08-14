# Workshop: Install Something You Choose with Nix

This workshop is where the Dell starts becoming **your** computer. Choose one
small app or command-line tool that you genuinely want, then learn how NixOS
represents it. The goal is not to collect lots of software. The goal is to be
able to add the next thing without copying a mystery command.

AI can help research a package, but you make the decision and verify its answer.
Use the provider-neutral
[software research prompt](../prompts/find-and-install-nix-software.md).

## First decide what kind of thing it is

Before searching for a Nix attribute, ask what job the software has:

| What you want | Where it usually belongs | Example |
| --- | --- | --- |
| An app or command used across the laptop | `environment.systemPackages` | a media player or drawing app |
| A program needing system integration | a NixOS `programs.*` or `services.*` option | a service, virtualisation tool, or special file manager |
| A dependency for one coding project | that project's flake or development shell | a Python library used by one program |
| Something to try once | a temporary `nix shell` | a new command you are investigating |

This repository owns the Dell's operating system. A future programming
repository should own its own libraries and development environment. Do not add
every Python, Go, or Gleam project dependency to the laptop configuration.

The NixOS manual warns that installing a package alone is sometimes
insufficient because software may need D-Bus, systemd, or other integration. It
recommends checking for a NixOS option. That is why this decision comes before
editing a package list.

## Write down the request

In your notes, complete these sentences:

```text
I want to install:
I want it because:
I expect to start it by:
It belongs to the whole laptop / one project / one experiment because:
```

Avoid private account details. The name and purpose of an ordinary application
are enough for research.

## Search the same NixOS release as the repository

1. Open [NixOS package search](https://search.nixos.org/packages).
2. Select the **26.05** channel and `x86_64-linux` system.
3. Search for the software's normal name.
4. Record the package attribute, version, license, supported platform, and the
   executable names shown in the result.
5. Search [NixOS options](https://search.nixos.org/options) for the same name.
6. Open the software's official documentation if its setup is unclear.

The package attribute and executable can differ. For example, the package
attribute `zed-editor` supplies the `zeditor` command. Do not guess either name.

Then ask the repository's locked Nixpkgs whether the proposed attribute exists.
Replace `hello` with the attribute you found:

```console
nix eval --raw .#nixosConfigurations.dell-laptop.pkgs.hello.pname
```

This is stronger evidence than asking whether the attribute exists somewhere on
the internet: it evaluates the Nixpkgs revision pinned by this repository's
`flake.lock`. A missing-attribute error means the answer needs more research.

## Try a package without making it permanent

For a simple command-line package, a temporary shell is a useful experiment:

```console
nix shell .#nixosConfigurations.dell-laptop.pkgs.hello --command hello
```

When the command exits, it has not been added to the system configuration. The
official [Nix shell tutorial](https://nix.dev/tutorials/first-steps/ad-hoc-shell-environments.html)
explains this temporary model.

There is an architecture boundary: a Dell package is built for
`x86_64-linux`. You can run it only from an `x86_64-linux` desktop, WSL 2
environment, NixOS installer, or the installed Dell—not directly on a Mac or an
ARM machine. A differently shaped desktop can still evaluate the attribute and,
when a suitable builder is configured, build the Dell system.

Not every graphical program has a useful command-line trial. For one of those,
verify the attribute now, build the configuration, and launch the app only after
the Dell is installed.

## Declare the software

Put the declaration beside the responsibility it serves:

- a development tool belongs in `modules/development.nix`;
- a desktop-wide application belongs in `modules/desktop.nix`;
- a Dell-specific choice can remain in `hosts/dell-laptop/default.nix`;
- software with a NixOS module should use its documented `programs.*` or
  `services.*` option in the appropriate module.

Do not create a new module merely to hide a one-line package list. Create one
later if several settings form a capability with a clear name and reason to
exist.

For an ordinary package, add the verified attribute to an existing list:

```nix
environment.systemPackages = with pkgs; [
  # Existing packages stay here.
  hello
];
```

Different modules may each define `environment.systemPackages`; NixOS merges
those lists. The package does not have to move into one giant central list.

Do not use `apt`, `nix-env -i`, `nix profile install`, a `curl | sh` installer,
or an application's self-updater for a permanent system choice. Those create a
second, undeclared way for the laptop to acquire software. If no suitable Nix
package or option exists, stop and research packaging rather than disguising a
manual installation as configuration.

## Prove the change before activating it

On the desktop's `x86_64-linux` Nix environment:

```console
nix fmt
git diff
nix eval .#nixosConfigurations.dell-laptop.config.environment.systemPackages \
  --apply 'packages: map (package: package.name) packages'
nix build .#nixosConfigurations.dell-laptop.config.system.build.toplevel
```

The complete build requires the reviewed storage and boot module described in
Lesson 10. If that work is not ready, the package evaluation is still useful;
finish the complete build at the normal Lesson 10 gate.

After NixOS is installed on the Dell, test a system change before making it the
next boot default:

```console
sudo nixos-rebuild test --flake .#dell-laptop
```

Launch the program and check the job you installed it to do. If it works, make
the tested generation persistent:

```console
sudo nixos-rebuild switch --flake .#dell-laptop
```

Both commands are amber actions because they change the running Dell. Read the
diff and the exact command with an adult first.

## Removing software is also declarative

Remove the package or option from the file, inspect the diff, and repeat the
build and test process. The NixOS manual describes this as the declarative
uninstall: remove the package from `environment.systemPackages` and rebuild.
You do not need to hunt for an uninstaller supplied by the app.

## Checkpoint

Use the path you actually changed instead of the example path:

```console
git status --short
git add modules/desktop.nix PROGRESS.md
git diff --staged
git commit -m "feat: add my chosen Dell software"
git push
```

## Completion checklist

- [ ] I chose software for a real reason rather than copying the example.
- [ ] I classified it as laptop software, system integration, a project
  dependency, or a temporary experiment.
- [ ] I checked both NixOS packages and NixOS options for release 26.05.
- [ ] I confirmed the attribute against this repository's locked Nixpkgs.
- [ ] I know the package attribute and the command used to start it.
- [ ] I can explain why its declaration belongs in the file I changed.
- [ ] I inspected the diff and built as much of the configuration as the current
  lesson permits.
- [ ] I can explain how to remove the software and return to the previous Git
  version.
- [ ] I checked the software-workshop box in [PROGRESS.md](../PROGRESS.md).

The package-management rules in this workshop follow the current
[NixOS 26.05 manual](https://nixos.org/manual/nixos/stable/#sec-package-management):
declare system packages, check whether integrated software has a NixOS option,
and remove declarations to uninstall them.

Next: [Lesson 10](10-build-before-install.md).
