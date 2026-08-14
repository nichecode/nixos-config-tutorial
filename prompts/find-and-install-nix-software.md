# Prompt: Help Me Install Software Through Nix

Copy this prompt into the AI assistant you choose. Replace the bracketed text
and attach only the named, non-secret repository files.

```text
Act as my NixOS research tutor. I am learning, so do not make the change for me
or give me unexplained commands.

I want [SOFTWARE NAME] because [WHAT I WANT TO DO]. My laptop configuration is
for x86_64-linux and pins NixOS 26.05 in flake.lock.

First work read-only. Inspect only these files:
- flake.nix
- flake.lock
- hosts/dell-laptop/default.nix
- the modules imported by that host

Help me answer these questions:
1. Is this laptop-wide software, a NixOS-integrated program or service, a
   dependency for one project, or only a temporary experiment? Explain why.
2. Is there a package in the pinned release? Give its exact Nix attribute,
   version, license, supported platform, and executable name. Do not guess.
3. Is there a programs.* or services.* NixOS option that should be used instead
   of, or together with, environment.systemPackages?
4. Which existing file owns this responsibility, and why? Do not invent a new
   module only to shorten a list.
5. Give me a read-only nix eval command that verifies the attribute against this
   repository's locked nixpkgs. If appropriate, give me a temporary nix shell
   test and say which machine architecture can run it.
6. Link the exact NixOS package result, NixOS option result, and relevant
   upstream documentation. Label facts, inferences, and recommendations.
7. Ask me two questions that check whether I understand the answer.

Do not recommend apt, nix-env, nix profile, curl-pipe-shell, a global npm/pip
install, or an application self-updater as the first solution. Do not use an
unstable input merely to get a newer version. Explain any exception instead.
Do not ask for or reproduce passwords, tokens, private keys, serial numbers, or
private network details.

Stop after the research. Wait for me to choose whether to proceed. If I ask for
editing help later, propose the smallest diff, explain every changed line, and
ask me to run git diff and the checks myself. Never run sudo, activate a NixOS
generation, commit, or push on my behalf.
```

## How to check the answer

- Open every cited page yourself.
- Confirm that package search is set to NixOS 26.05 and `x86_64-linux`.
- Run the proposed `nix eval` command from your repository.
- Compare the suggested file with the ownership rules in the workshop.
- Reject an answer that invents an attribute or skips the package-versus-option
  question.

If the assistant and Nix disagree, Nix is evidence. Give the exact error to the
[error investigation prompt](explain-an-error.md) and investigate one cause at
a time.
