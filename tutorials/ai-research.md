# Field Guide: Research With AI

AI can be a patient tutor, search assistant, critic, and pair programmer. It can
also produce an old option name, invent a package, misunderstand your machine,
or give a convincing explanation with a broken citation. Treat its output as a
lead to investigate, not as evidence by itself.

Use this field guide whenever a lesson raises a question.

## Choose the right kind of help

Give the assistant a clear role and boundary:

- Learn an idea with the [tutor prompt](../prompts/tutor.md).
- Preserve the exercise with the [hint prompt](../prompts/ask-for-a-hint.md).
- Gather and verify evidence with the
  [research prompt](../prompts/research-a-question.md).
- Diagnose one failure with the
  [error-explanation prompt](../prompts/explain-an-error.md).
- Look for mistakes with the [diff-review prompt](../prompts/review-my-diff.md)
  or [challenge prompt](../prompts/challenge-my-conclusion.md).
- Make an already-understood edit within a narrow boundary with the
  [safe-implementation prompt](../prompts/safe-implementation.md).

Do not begin with “fix everything”. Decide whether you need teaching, research,
diagnosis, review, or implementation. Ask for one of them at a time.

## 1. Ask a decision-shaped question

“Tell me about filesystems” is too broad. Prefer:

> For this single-disk Dell laptop, what facts should I gather before choosing
> ext4 or Btrfs? Do not recommend one yet.

State what you are deciding, what you already know, and what is out of scope.
Remove private information before sharing context.

## 2. Inspect local evidence first

The real repository and laptop outrank a generic answer. Depending on the
question, start with safe evidence such as:

```console
git status
git diff
nix flake metadata
nix eval .#nixosConfigurations.dell-laptop.config.networking.hostName
```

For hardware, use the read-only commands from Lesson 07. Never share machine
serials, service tags, addresses, credentials, or decrypted secrets.

## 3. Ask for primary sources

For Nix work, prefer:

1. the current [NixOS manual](https://nixos.org/manual/nixos/stable/);
2. [nix.dev](https://nix.dev/);
3. the [Nix manual](https://nix.dev/manual/nix/stable/);
4. upstream Nixpkgs options, source, and tests;
5. maintained project documentation, such as
   [Disko's repository](https://github.com/nix-community/disko).

A blog or forum can help discover vocabulary, but it does not override the
software's owning documentation.

Ask the assistant for direct links and the relevant section. Then open every
important link. A link that exists but does not support the sentence is not a
valid citation.

## 4. Keep a small claim ledger

For a substantial decision, create `research/TOPIC.md`:

```markdown
# Question

[The decision I need to make]

## Evidence

- Claim:
  Source:
  Version or date:

## Inferences

- [What I think the evidence means for this laptop]

## Decision

- [What I chose, why, and what would make me reconsider]

## Unknowns

- [What still needs a test or a human decision]
```

Evidence is what a source or command directly establishes. An inference is your
reasoned interpretation. A recommendation is a choice. Keeping them separate
makes it easier to discover mistakes.

## 5. Test the smallest claim

Prefer a read-only query, evaluation, or build before editing. After an edit:

```console
git diff
nix flake check
```

The exact test depends on the claim. A passing check is evidence about what it
actually exercised—not proof that unrelated hardware or future boots will work.

## 6. Ask AI to challenge the answer

After forming a conclusion, start a fresh message:

> Try to disprove this conclusion. Identify assumptions, missing evidence,
> version-sensitive facts, and the cheapest safe test that could show it is
> wrong.

You make the final decision and record the remaining uncertainty.

## Practice investigation

Research this question without editing the NixOS configuration:

> What does `system.stateVersion` control, and should it automatically change
> whenever NixOS is upgraded?

Use [the research prompt](../prompts/research-a-question.md), verify the answer
against current official documentation, and write
`research/system-state-version.md`. Ask a reviewer—or a second AI session—to
challenge your conclusion.

## Completion checklist

- [ ] I wrote a precise question before asking AI.
- [ ] I inspected relevant local evidence first.
- [ ] I opened every important citation and checked the adjacent claim.
- [ ] I labelled evidence, inference, recommendation, and unknowns separately.
- [ ] I ran a safe test where one was possible.
- [ ] I asked for a challenge to my conclusion.
- [ ] I recorded what I learned in my repository.
- [ ] I updated [PROGRESS.md](../PROGRESS.md).
