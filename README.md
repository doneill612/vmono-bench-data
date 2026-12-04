# vmono-bench-data

Data for vmono-bench, the benchmark in `bench/` of
[vmono](https://github.com/doneill612/vmono). The system that builds, runs and
scores the benchmark lives there, and its `bench/README.md` defines the formats
used here. What it is run against lives here.

## Layout

```
fixtures/<name>/
  fixture.toml          the repos: name, mode (active or reference), role,
                        git (a URL), rev (a full commit hash), import_path
  requirements.txt      third-party Python distributions, name==version per line
  package/purpose.md    the package's text, handed to vmono
  package/context.md
  package/notes.md
  handwritten/AGENTS.md the hand-rolled arm's context file
tasks/<name>/
  task.toml             the fixture, the family, the session name, and one
                        [upstream.<repo>] table per repo the change touches
  instruction.md        what the agent is asked, the same in every arm
```

A task is a change that was made upstream across several repositories, such as
a pair of pull requests. The agent starts from each repository's `rev`. Each
`[upstream.<repo>]` table names the commit that made the change (`gold`), the
test files that commit added or changed, and the command that runs them. When
the benchmark is built, those tests become the hidden tests and the rest of the
change becomes the reference solution. A task passes only if every repository
it touches passes.

vmono pins this repository by commit in `bench/datasets.lock.toml`. To work on
it, build from a checkout:

```sh
just bench-validate --data ../vmono-bench-data --task <name>
```

## What we write, and what we do not copy

Everything in this repository is our own: package text, hand-written context
files, instructions and task files. Upstream code, patches and tests are never
committed here. They are fetched at their pinned commits when tasks are built,
and stay under the upstream licenses. Each fixture lists the licenses of its
repositories.

Which upstream changes make a good task is public information: the pull
requests, their commits and the test files they touched. Instructions are
written from the upstream specification, issues and pull requests, never from
another benchmark's prompts.

## Accepting a task

- `oracle` scores 1 on every key and `nop` fails every `repo_<name>`, in all
  three arms, twice in a row.
- It does so on both amd64 and arm64. Images install only pure-Python wheels.
- The instruction does not say which repositories need changes, and states any
  public name the hidden tests rely on that the specification leaves open.
- The package text and the hand-written context file hold the same facts,
  written as a maintainer would know them, without the answer.

Changes merged before a model's training cutoff may be in its training data.
That affects every arm alike, and a report on such tasks says so.
