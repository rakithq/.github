# Contributing to Rakit

Thank you for your help. This file applies to all Rakit repositories. A
repository can have its own `CONTRIBUTING.md` with more rules.

## Before you start

- For a small fix (a typo, a broken link, a clear bug), open a pull request.
- For a new feature or a large change, open an issue first. Then we can agree
  on the design before you write code.
- For a question, use the Discussions tab of the repository.
- For a security problem, do not open an issue. Read [SECURITY.md](SECURITY.md).

All contributors must follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Branches

Rakit uses git flow:

- `develop` has the work for the next release. It is the default branch.
- `main` has the released versions only. Each release has a tag `vX.Y.Z`.
- `feature/<name>` is for new work. Start it from `develop`.
- `release/<version>` and `hotfix/<version>` are for the maintainers.

Open your pull request to `develop`. The maintainers merge feature pull
requests with "Squash and merge".

## Commits and pull requests

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for
the pull request title, because the title becomes the commit message on
`develop`. Examples:

```text
feat(ui): add the flex layout
fix(ui): stop a crash when a style sheet is empty
docs: explain the build presets
```

Use one of these types: `feat`, `fix`, `perf`, `refactor`, `test`, `docs`,
`build`, `ci`, `chore`. Mark a change that breaks the C API with `!` (for
example `feat(ui)!: ...`) and explain the break in the pull request.

In the pull request description, tell what the change does and why. Link the
issue, for example `Closes #12`.

## Build and test

Each repository explains its build in its `README.md`. In short, you need
CMake 3.28 or later, Ninja and a C++23 compiler. Then run:

```sh
cmake --workflow --preset ci-sanitize
```

On Windows, run `cmake --workflow --preset ci-sanitize-msvc` from a developer
prompt.

## Code style

- Read `docs/coding-conventions.md` and `docs/c-api-rules.md` in the
  repository.
- Run `scripts/check-format.sh` and clang-tidy before you push. The
  repository `README.md` tells how.
- Add or change tests for each change of behavior.
- Write documentation and comments in simple English: short sentences, one
  idea in each sentence.

## Checks

CI builds and tests each pull request on Windows, Linux and macOS, with
sanitizers. It also checks the format, runs clang-tidy and compares the ABI
of the C API with `develop`. All checks must pass before a merge.

## License

Rakit uses the zlib license. When you contribute, you agree that your work is
under the license of the repository.
