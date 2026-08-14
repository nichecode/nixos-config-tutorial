# Workshop: Build the Development Workstation

The desktop is where you write and review this configuration. The Dell is the
machine this module describes. You can build the Dell configuration safely on an
`x86_64-linux` desktop or WSL 2 environment before the laptop is installed.

After installation, the same declared tools run locally on the Dell. You can
later use SSH from the desktop, but remote access is not required for this
workshop.

## Design the toolset before installing it

The first toolset has seven jobs:

| Job | Declared tools |
| --- | --- |
| Editor | Zed |
| Nix | nixd and nixfmt |
| Python | Python, uv, Ruff, and basedpyright |
| Go | Go, gopls, and Delve |
| Gleam | Gleam, Erlang, and rebar3 |
| Build support | GCC, Make, and pkg-config |
| Coding agents | Zed Agent, OpenCode, and CPU-only Ollama |

Zed supports Python and Go natively; Gleam and Nix use extensions. Its Python
support uses basedpyright and Ruff, Go uses gopls and Delve, and Gleam's language
server is built into the `gleam` command. Read the current
[Zed Python](https://zed.dev/docs/languages/python),
[Go](https://zed.dev/docs/languages/go), and
[Gleam](https://zed.dev/docs/languages/gleam) pages before changing that set.

## Declare the Dell's tools

Create `modules/development.nix`:

```nix
{ pkgs, ... }:
{
  environment.systemPackages = with pkgs; [
    # Editor and repository tools
    zed-editor
    git
    gh

    # Nix
    nixd
    nixfmt

    # Python
    python3
    uv
    ruff
    basedpyright

    # Go
    go
    gopls
    delve

    # Gleam on the Erlang VM
    gleam
    erlang
    rebar3

    # Native build support used by some project dependencies
    gcc
    gnumake
    pkg-config

    # A provider-neutral terminal coding agent
    opencode
  ];

  services.ollama = {
    enable = true;
    package = pkgs.ollama-cpu;
  };
}
```

Import it from `hosts/dell-laptop/default.nix`:

```nix
imports = [
  ../../modules/desktop.nix
  ../../modules/development.nix
];
```

Why a module? This is one coherent capability: editor, language tooling, agent
frontends, and the local-model service. The host still chooses whether to import
it.

`ollama-cpu` is deliberate. A 2017 ultrabook normally has no supported discrete
compute GPU. Confirm the actual graphics hardware in `HARDWARE.md`; do not copy
CUDA or ROCm settings from a different machine.

The service listens on loopback by default and does not open the firewall. Keep
it that way: local AI does not need to become a network service.

## Evaluate on the desktop

Run these from the `x86_64-linux` Nix environment on the desktop:

```console
nix fmt
git diff
nix eval .#nixosConfigurations.dell-laptop.config.services.ollama.enable
nix eval .#nixosConfigurations.dell-laptop.config.services.ollama.openFirewall
nix eval .#nixosConfigurations.dell-laptop.config.environment.systemPackages \
  --apply 'packages: map (package: package.name) packages'
```

The first two results should be `true` and `false`; the package list should
contain the declared tools. None of these commands activates the desktop or
changes the Dell.

If the reviewed root-filesystem and bootloader module from the storage plan is
already present, also run the complete build. Otherwise, wait for Lesson 10:

```console
nix build .#nixosConfigurations.dell-laptop.config.system.build.toplevel
```

## Set up Zed without an account

Zed's editor does not require authentication. Open Zed, use
**Extensions** (`Ctrl+Shift+X`), and install the **Gleam** and **Nix** extensions.
Python and Go support are built in. Open the repository folder and use Zed's
integrated terminal to repeat the language version checks.

Zed documents that extensions may create files in `~/.local/share/zed/`. That is
per-user runtime state, not NixOS configuration and not something to commit.
See [installing Zed extensions](https://zed.dev/docs/extensions/installing-extensions)
and [Zed authentication](https://zed.dev/docs/authentication).

## Start with local AI

This course does not require the learner to open a paid AI-provider account or
manage API keys. Start with Ollama on the Dell. Online providers can be
considered later only when the account owner and, where appropriate, a guardian
have checked current eligibility, privacy, billing, and data-retention terms.

The old i7 and 16 GB of memory can run a small quantized model on the CPU, but it
will be slower and less capable than a large hosted model. Begin with the roughly
1 GB coding model rather than a 7B or larger model:

```console
ollama pull qwen2.5-coder:1.5b
ollama run qwen2.5-coder:1.5b "Explain a Python list in three sentences."
ollama list
```

Model weights live in Ollama's runtime state and are intentionally not committed
to Git. The exact model size and available tags are recorded in the
[Ollama model library](https://ollama.com/library/qwen2.5-coder).

Zed can automatically discover a running local Ollama model. Open the Agent
Panel, choose the model selector, and select the local model. Follow
[Zed's local-model guide](https://zed.dev/docs/ai/use-a-local-model) if it does
not appear.

OpenCode is a second agent interface. Ollama's supported integration can launch
it against the same model:

```console
ollama launch opencode --model qwen2.5-coder:1.5b
```

Do not let either agent edit `nixos-config` merely to prove it starts. The
post-install verification asks for a read-only explanation. Agent-assisted code
changes belong in a real project repository protected by Git. A small local
model is suitable for learning and short explanations; it may not reliably
perform large autonomous changes.

Zed's external-agent documentation makes an important boundary explicit: an
external agent owns its own runtime, authentication, provider terms, and data
handling. Installing an agent executable is not permission to create an account
or send private code to a provider. See
[Zed external agents](https://zed.dev/docs/ai/external-agents).

## Checkpoint

```console
git add modules/development.nix hosts/dell-laptop/default.nix PROGRESS.md
git diff --staged
git commit -m "feat: add the Dell development workstation"
git push
```

## Pre-install completion checklist

- [ ] I can explain the different jobs of the desktop and Dell.
- [ ] Every package in the module has a reason to be there.
- [ ] Ollama is CPU-only, loopback-only, and does not open the firewall.
- [ ] The declared package and service options evaluate on `x86_64-linux`.
- [ ] The complete build passes after the reviewed storage module exists.
- [ ] I committed the module and updated the development-configuration entry in
  [PROGRESS.md](../PROGRESS.md).

Next before installation: choose something for the Dell in the
[install-software workshop](install-software-with-nix.md), then continue to
[Lesson 10](10-build-before-install.md). After the reviewed installation, run the
[development-workstation verification](verify-development-workstation.md).
