# Lesson 04: Your First Flake

A flake declares named inputs and outputs. `flake.lock` records the exact input
revision, so a future build can use the same source.

Flakes are still labelled experimental in upstream Nix. This course uses them
deliberately because they give the configuration a clear, pinned entrypoint.

## Write the entrypoint

Create `flake.nix`:

```nix
{
  description = "My personal NixOS configuration";

  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.05";

  outputs = { nixpkgs, ... }:
    let
      system = "x86_64-linux";
      pkgs = import nixpkgs { inherit system; };
    in
    {
      packages.${system}.default = pkgs.hello;
    };
}
```

Read it from the outside inward. The input is stable NixOS 26.05; the system is
64-bit Intel/AMD Linux; the default package output is GNU Hello.

## Inspect and build

```console
nix flake show
nix build
./result/bin/hello
git status --short
```

The first flake command creates `flake.lock`. Open it, but do not hand-edit it.
It is machine-written evidence of the exact input.

## Checkpoint

```console
git add flake.nix flake.lock
git diff --staged
git commit -m "feat: add the first pinned Nix flake"
```

Explain the different jobs of `flake.nix` and `flake.lock`.

## Completion checklist

- [ ] I can identify the flake input and outputs.
- [ ] `nix flake show` displays my default package.
- [ ] The package builds and runs.
- [ ] I inspected both flake files before committing them.
- [ ] I can explain why `flake.lock` is committed but not hand-edited.
- [ ] I ticked Lesson 04 in [PROGRESS.md](../PROGRESS.md).

Next: [Lesson 05](05-development-shell.md).
