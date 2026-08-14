# Lesson 00: Create and Own the Project

The goal is not merely to install NixOS. The goal is to build a system whose
important choices you can explain.

## Create your repository from the template

While viewing the template on GitHub:

1. Select **Use this template**, then **Create a new repository**.
2. Choose your own GitHub account as the owner.
3. Name it `nixos-config`.
4. Choose **Private** while it may contain laptop or network details.
5. Create the repository.

Do not fork it. A repository generated from a template begins an independent
project and history.

## Clone your repository

On your new `nixos-config` page, copy its SSH or HTTPS clone address:

```console
git clone YOUR-CLONE-ADDRESS
cd nixos-config
git remote -v
```

The remote must name **your GitHub account**, not `nichecode`. If it does not,
stop and find out why before making changes.

If Git asks who you are, configure your identity in this repository:

```console
git config user.name "YOUR NAME"
git config user.email "YOUR EMAIL OR GITHUB NOREPLY ADDRESS"
```

These settings become the author on future commits. They are different from a
password or login token. Use GitHub's `noreply` address if you do not want a
private email written into commits.

## Make a system brief

Create `MY_SYSTEM.md` in the repository root. Write short answers to:

- What operating system and CPU architecture does the desktop use?
- Where will Nix commands run during the tutorial: Linux, WSL 2, or another
  `x86_64-linux` environment?
- What exact Dell model is this?
- What does `/sys/devices/virtual/dmi/id/product_name` report on the Dell?
- What operating system is on it now?
- Must that system be kept, or may the whole disk eventually be replaced?
- What is the laptop for?
- Which desktop sounds better to try first: GNOME or Plasma?
- Which programs and games are essential?
- Which language do you want to learn first: Python, Go, or Gleam?
- Do you want AI to run locally, online with an approved provider, or both?
- What data is already backed up, and how has the backup been tested?
- What do you want to learn by doing this?

It is fine to write **unknown**. An explicit unknown is safer than a hidden
assumption.

Do not include a serial number, service tag, password, product key, home address,
or private network details.

## Checkpoint

Read the file back, inspect the change, and make it your first authored commit:

```console
git status
git diff
git add MY_SYSTEM.md
git commit -m "docs: describe my laptop goals"
git push
```

Explain in your own words: what is the difference between the template
repository and your repository?

## Completion checklist

- [ ] I generated `nixos-config` from the template instead of forking it.
- [ ] My GitHub account owns the new private repository.
- [ ] `git remote -v` points to my repository.
- [ ] I wrote a sanitized `MY_SYSTEM.md` in my own words.
- [ ] I inspected the diff before committing it.
- [ ] I pushed my first authored commit.
- [ ] I ticked Lesson 00 in [PROGRESS.md](../PROGRESS.md) and committed it.

Next: [Lesson 01](01-git.md).
