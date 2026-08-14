# Start Here: Make This Project Yours

You are going to create a new repository **as the first lesson**. It will have
its own history and become your personal configuration.

## 1. Open the public course

Open the public template repository in a browser. You do not need to join it as
a collaborator or fork it.

Do not clone the template yet. Reading it is not the same as making it yours.

## 2. Begin Lesson 00

Open [Lesson 00](tutorials/00-own-the-project.md) in GitHub. It teaches you to:

- generate your own private `nixos-config` from the template;
- clone and verify the repository;
- define what you want the Dell to become;
- make your first authored commit;
- start recording progress in Git.

## 3. Keep one safe working rule

Before every commit:

```console
git status
git diff
```

Before every system change, be able to explain what the command will change and
how you will get back. For storage or installation, get a second human review.

Your repository is the notebook, experiment, configuration, and decision
history. An AI assistant can help you investigate, but you remain responsible
for every command and change.

## The two machines have different jobs

```mermaid
flowchart LR
    D["Desktop<br/>learn, edit, research, build"]
    G["Private GitHub repository<br/>history and handoff"]
    L["Dell XPS 13<br/>probe, install, activate, code"]

    D -->|commit and push| G
    G -->|clone and pull| L
    D -.->|optional later: SSH| L
```

The desktop is the control machine. Use it for the tutorial, GitHub, AI-assisted
research, reviewing diffs, and—if it has an `x86_64-linux` Nix environment—safe
evaluation and builds. The Dell is the target. Commands that inspect its real
hardware or activate NixOS must run on the Dell.

Do not copy generated hardware data from the desktop into the Dell host module.
Git carries reviewed configuration between machines; it does not make their
hardware interchangeable.

## Before Lesson 02

The Nix exercises require an `x86_64-linux` Nix environment. Choose the least
disruptive route that fits the desktop's current system:

- On Linux, install Nix using the current instructions on
  [nix.dev](https://nix.dev/install-nix).
- On Windows, use a Linux environment in WSL 2 for the learning and build
  lessons.
- If another Linux or macOS computer already has Nix, the early language and
  flake lessons can be done there; the host still targets `x86_64-linux`.

Installing Nix or enabling WSL changes the desktop, so read the official
instructions and keep its recovery information first. The Dell's installer USB
comes later, after the configuration and recovery plan have been reviewed on the
desktop.
