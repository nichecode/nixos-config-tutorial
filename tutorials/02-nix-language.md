# Lesson 02: Nix Is a Language for Values

NixOS configuration is written in the Nix expression language. Start with
values before thinking about operating systems.

## Explore in the REPL

On a machine with Nix installed, start:

```console
nix repl
```

Predict each result before entering it:

```nix
1 + 2
"nix" + "os"
[ "git" "nix" "linux" ]
{ laptop = "dell"; purpose = "learning"; }
let name = "my-laptop"; in "host: ${name}"
(x: x * 2) 7
map (x: x * 2) [ 1 2 3 ]
```

Notice that an attribute set uses `name = value;`, a list separates values with
spaces, and a `let` gives a value a local name. Nix evaluates expressions to
values; it is not a sequence of shell instructions.

Leave with `:q`.

## Write an exercise file

Create `exercises/02-values.nix` containing an attribute set with:

- a `hostname` string;
- a `packages` list of three strings;
- a `learningNix` Boolean;
- a `greeting` computed with `let ... in`.

Evaluate it:

```console
nix eval --file exercises/02-values.nix
```

If stuck, use [the hint prompt](../prompts/ask-for-a-hint.md), not a request for
a finished file.

## Checkpoint

```console
git add exercises/02-values.nix
git diff --staged
git commit -m "learn: practise Nix values"
```

Explain why `{ packages = [ "git" ]; }` is a value rather than an installation
command.

## Completion checklist

- [ ] I predicted the REPL results before evaluating them.
- [ ] I can identify strings, lists, attribute sets, functions, and `let`.
- [ ] My exercise evaluates successfully.
- [ ] I inspected and committed the exercise.
- [ ] I asked for a hint instead of copying a solution when I was stuck.
- [ ] I ticked Lesson 02 in [PROGRESS.md](../PROGRESS.md).

Next: [Lesson 03](03-build-a-package.md).
