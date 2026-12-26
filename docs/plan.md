# Plan for the first version of Test runner

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `Test runner: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Read [`src/tooling.ts` of the plugin SDK](https://github.com/denote-io/denote-plugin-sdk/blob/v0.3.0/src/tooling.ts), the
section "Linters, builds, and interactive terminals" of
[`docs/plugins.md`](https://github.com/denote-io/denote/blob/main/docs/plugins.md), and the Compiler plugin as the working
`build` provider ([`src/index.ts`](https://github.com/denote-io/denote-compiler/blob/main/src/index.ts)
and its other files).

One `tooling` provider of kind `build`, id `denote.test-runner.tests`, title
"Tests". The host owns the command: the user configures and approves
`npm test`, `cargo test`, `pytest`, or `go test ./...` in Denote's tooling
settings, so tests get a command slot separate from the Compiler's build.
`parse` turns the output into diagnostics for failures (file, line, message)
and notices with the summary.

Pure parsers, detected per run: TAP 13/14 (YAML block, SKIP, TODO, bail out);
JUnit XML (small tolerant reader written in the plugin); Vitest and Jest
default reporters; `cargo test`; pytest; `go test` text and `-json`.
Model: suites and tests with status, duration, message, location.

Also: sidebar view "Test results" (failed first, counts per suite, the 5
slowest tests), status item ("Tests: 41 passed, 2 failed"), last 20 run
summaries in storage with newly failing and fixed tests against the previous
run. Commands: show the last run, copy the failing tests, show the run
history, clear the run history. Check in the host that a worker may update
sidebar and status from `parse` and that `tooling` combines with these
permissions; if not, keep `tooling` and commands and say so in the README.
Permissions: tooling, commands, sidebar, status, clipboard-write.
Not yet possible: running or debugging one test from the editor or a tree
with buttons (the worker cannot choose the executable or its arguments),
watch mode, coverage in the gutter.
