# Verify the Development Workstation

This page belongs in the NixOS tutorial because it tests a claim made by the
configuration: the Dell is ready for Python, Go, Gleam, Zed, and local coding
agents.

It is not a programming course. The programs below are disposable smoke checks,
not projects to publish or keep in `nixos-config`.

## 1. Confirm the declared executables

After the reviewed installation and activation, run on the Dell:

```console
zeditor --version
python3 --version
uv --version
ruff --version
basedpyright --version
go version
gopls version
dlv version
gleam --version
erl -version
rebar3 version
nixd --version
opencode --version
ollama --version
```

Every command should resolve from the installed NixOS system. Nixpkgs names the
Zed executable `zeditor`; the graphical application menu still shows Zed.

A version string proves only that an executable starts. The next checks exercise
the actual runtimes and compilers.

## 2. Create a disposable check area

Create a directory outside `nixos-config`:

```console
mkdir -p ~/toolchain-smoke-check
cd ~/toolchain-smoke-check
```

Do not initialize Git here and do not push this directory. It is generated
verification state. Real learning projects get their own repositories later.

## 3. Exercise Python

```console
uv init --vcs none python-smoke
cd python-smoke
uv run main.py
ruff check .
ruff format --check .
basedpyright main.py
cd ..
```

This proves that Python runs, uv can create an isolated project environment, and
the declared linter, formatter, and language server can read the generated code.

## 4. Exercise Go

```console
mkdir go-smoke
cd go-smoke
go mod init example.com/smoke
zeditor .
```

In Zed, create `main.go` with this deliberately tiny program:

```go
package main

import "fmt"

func main() {
    fmt.Println("Go toolchain works")
}
```

Then run:

```console
gofmt -w main.go
go run .
go vet ./...
cd ..
```

This proves that Zed can edit the folder and the Go formatter, compiler, runtime,
and analyser agree on the program.

## 5. Exercise Gleam and Erlang

```console
gleam new gleam_smoke
cd gleam_smoke
gleam run
gleam test
cd ..
```

The generated program proves that Gleam can resolve its starter dependencies,
compile to the declared Erlang runtime, execute, and run tests.

## 6. Exercise Zed's language support

Open each smoke-check folder in Zed. Python and Go support are built in. Install
only the **Gleam** and **Nix** extensions described in the workstation workshop.

For each language:

1. open its source file;
2. hover over a value or function and look for type information;
3. introduce a harmless syntax error and confirm that diagnostics appear;
4. undo the error and confirm the diagnostic disappears;
5. inspect Zed's language-server logs if it does not work.

Do not count syntax colouring alone as language-server verification.

## 7. Exercise local AI without editing

Confirm the local model responds:

```console
ollama run qwen2.5-coder:1.5b \
  "Explain what the generated Python main.py does. Do not suggest changes."
```

Open Zed's Agent Panel and select the local Ollama model. Ask the same read-only
question about `python-smoke/main.py`. Then launch OpenCode against the local
model and ask it only to explain the smoke-check directory:

```console
ollama launch opencode --model qwen2.5-coder:1.5b
```

The pass condition is modest: both interfaces can reach the local model and give
a relevant explanation without editing files. Agent-driven implementation is a
separate skill practised in a real project repository with Git protection.

## 8. Record the evidence, not the programs

In `nixos-config`, add a short dated note to `HARDWARE.md` recording:

- which verification commands passed;
- whether Zed diagnostics worked for all three languages;
- which local model was tested;
- any failure that still needs investigation.

Do not copy the smoke programs or downloaded model data into the repository.

## Where programming tutorials belong

When he chooses a language to learn, create a separate repository such as
`python-learning`, `go-learning`, or `gleam-learning`. That repository can own:

- exercises and programs;
- language-specific dependencies and lock files;
- tests and CI;
- learning notes;
- AI-assisted changes and their review history.

The NixOS repository owns the machine that supplies the tools. Each programming
repository owns the code written with those tools.

## Completion checklist

- [ ] Every declared executable starts on the Dell.
- [ ] The generated Python program and all three checks pass.
- [ ] The Go smoke program runs and passes `go vet`.
- [ ] The generated Gleam program runs and its tests pass.
- [ ] Zed shows real language-server diagnostics for Python, Go, and Gleam.
- [ ] Zed Agent and OpenCode can reach the local model without editing files.
- [ ] I recorded the results in `HARDWARE.md`, not the smoke programs.
- [ ] I understand why real programming work belongs in another repository.
- [ ] I updated the development-verification entry in
  [PROGRESS.md](../PROGRESS.md).

Next: [Lesson 12](12-operate-and-improve.md).
