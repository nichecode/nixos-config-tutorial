# Build Your Own NixOS Laptop

This is a hands-on course for turning a Dell laptop into a personal NixOS
system that you understand and control.

It is a **starter**, not somebody else's finished configuration. You will make
the important choices, write the Nix, test it, and gradually turn the generated
repository into your own `nixos-config`.

## Begin here

1. Read [START_HERE.md](START_HERE.md).
2. Work through the lessons in order.
3. Tick the boxes in [PROGRESS.md](PROGRESS.md).
4. Make a small commit at every checkpoint.
5. Ask questions whenever a command does not make sense.

This starter is public, but the personal repository created from it should be
private. Maintainers should read [OWNER_SETUP.md](OWNER_SETUP.md); learners
should let Lesson 00 create an independent repository under their own account.

The course deliberately stops before giving a generic disk-install command.
Installing an operating system can erase a disk, and the correct plan depends
on the exact laptop and whether you are replacing or keeping its current OS.

## Lessons

| Lesson | What you will learn | What you will create |
| --- | --- | --- |
| [00](tutorials/00-own-the-project.md) | Create and own your repository | `nixos-config` and `MY_SYSTEM.md` |
| [01](tutorials/01-git.md) | Use Git as a history of decisions | Your first authored commits |
| [AI research](tutorials/ai-research.md) | Investigate and verify AI-assisted answers | A cited research note |
| [02](tutorials/02-nix-language.md) | Read and evaluate Nix | Small Nix exercises |
| [03](tutorials/03-build-a-package.md) | Build without installing globally | A store result |
| [04](tutorials/04-first-flake.md) | Pin inputs and define outputs | `flake.nix` and `flake.lock` |
| [05](tutorials/05-development-shell.md) | Make project tools reproducible | A development shell |
| [06](tutorials/06-first-nixos-system.md) | Describe a NixOS system | A host entrypoint |
| [07](tutorials/07-learn-your-hardware.md) | Gather facts from the Dell | `HARDWARE.md` |
| [08](tutorials/08-plan-storage.md) | Design storage safely | `INSTALL_PLAN.md` |
| [09](tutorials/09-desktop-and-user.md) | Choose the human-facing system | Desktop and user modules |
| [Dev workstation](tutorials/development-workstation.md) | Declare Zed, languages, and local coding agents | A development module |
| [Install software](tutorials/install-software-with-nix.md) | Find, test, declare, and remove software with Nix | A personal software choice |
| [10](tutorials/10-build-before-install.md) | Prove the configuration builds | A verified system closure |
| [11](tutorials/11-install-gate.md) | Review before changing disks | A reviewed installation plan |
| [Dev verification](tutorials/verify-development-workstation.md) | Prove the installed toolchain works | Disposable smoke checks |
| [12](tutorials/12-operate-and-improve.md) | Update, test, switch, and roll back | A repeatable operating routine |

## Safety model

Safety is about the **impact of an action**, not the age or skill of the person
typing it.

- **Green:** reading files, `git diff`, `nix repl`, evaluation, and builds.
- **Amber:** commands using `sudo`, activating a configuration, changing the
  network, or publishing a repository. Pause and inspect the exact change.
- **Red:** partitioning, formatting, installing an OS, deleting data, handling
  secrets, or changing recovery access. Get a second human review and a tested
  backup first.

Never paste passwords, recovery codes, private keys, API tokens, decrypted
secrets, or machine serial numbers into Git, an issue, or an AI chat.

## AI is a tutor, not an authority

The prompts in [prompts/](prompts/) work with a local model, Gemini, ChatGPT,
Claude, or another assistant. A useful assistant explains evidence, asks you to
reason, and shows a diff. It does not replace understanding or make red actions
safe. The [AI research field guide](tutorials/ai-research.md) teaches a reusable
loop: inspect local evidence, ask a precise question, verify primary sources,
test the smallest claim, and challenge the conclusion.

## Primary references

- [Nix language basics](https://nix.dev/tutorials/nix-language.html)
- [Nix first steps](https://nix.dev/tutorials/first-steps/)
- [Nix flakes](https://nix.dev/concepts/flakes.html)
- [NixOS manual](https://nixos.org/manual/nixos/stable/)
- [Disko](https://github.com/nix-community/disko)
- [GitHub template repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository)

This course uses the current stable NixOS release branch, `nixos-26.05`.
Flakes are still described as experimental by upstream Nix, but are used here
intentionally because the finished configuration is a flake-based repository.

The course is available under the [MIT License](LICENSE). Never copy private
learner configuration, support logs, screenshots, or hardware identifiers back
into this public starter.
