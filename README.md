# Rust Template

[![Copier](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/copier-org/copier/master/img/badge/badge-grayscale-inverted-border-orange.json)](https://github.com/copier-org/copier)

A [Copier](https://copier.readthedocs.io/en/stable) template for Rust projects.


## Create a Project

```bash
$ uv tool install copier
$ copier copy --trust gh:karshosphere/template-rs path/to/project
```

Copier asks for:
* **Project Name** and an optional **Project Description**.
* **Release Targets:** platforms `make release` builds for, or none. The same targets as the Go and C/C++ templates, cross-compiled with cargo-zigbuild.
* **macOS Runner:** whether CI also checks the project on a GitHub macOS runner and builds the Apple targets there natively. Cross-compiling covers most projects; this is for code that only runs on macOS, or crates that link Apple frameworks, which zig cannot. macOS runners cost ten times the Linux rate on private repositories.

`--trust` lets the template run `git` to create the repository and its first commit.

Your name, email and GitHub user come from `~/.config/copier/settings.yml`, and are left empty without it:

```yaml
defaults:
  user_name: "karsh"
  user_email: "karshmail@icloud.com"
  github_user: "karnull"
```


## Update a Project

From the project root:

```bash
$ copier update --defaults --answers-file .copier-rs-answers.yml
```


## What a Project Gets

* A `main` that takes arguments and prints `--help` and `--version`, using only the standard library. The Makefile compiles in the version CI is releasing, so the binary reports it; local builds use `git describe --tags`. `Cargo.toml` has no version of its own, so the release tags stay the only place it is kept.
* Unit tests for the argument handling, and `tests/cli.rs`, which checks the built binary's `--help` and `--version`.
* A `Makefile`:
  * `make build` builds debug binaries into `target/debug/`.
  * `make format` formats the sources with rustfmt; `make format-dry-run` fails if any need it.
  * `make test` runs clippy with warnings as errors, then the tests.
  * `make release` cross-compiles a stripped binary per release target into `dist/` with cargo-zigbuild, for each binary listed in `BINARIES`. Linux builds link musl statically.
  * Every target covers the whole Cargo workspace, so a project can split into several crates and binaries without editing the Makefile beyond `BINARIES`.
* A dev container with Rust, rustfmt, clippy, gcc, make, zig and cargo-zigbuild.
* With the macOS runner, a `make native-setup` target that installs the Rust the Dockerfile pins, using the runner's rustup. `make release` then builds the Apple targets only on macOS, natively, and the others only in the dev container.
* The shared CI from [template-github-ci](https://github.com/karshosphere/template-github-ci): it runs the four make targets in the dev container, works out each release's version from the commit messages, and publishes a GitHub release on each merge to main.
* A `renovate.json` using the shared Renovate settings, and a `Cargo.lock`. The project owns both; updates never overwrite them.


## Maintaining the Template

* There is no `VERSION` file or changelog. CI works out each release's version from the commit messages, starting at `0.1.0`: `X` for a change that breaks `copier update` in existing projects, marked with `!` after the type as in `feat!:`, `Y` for `feat:`, and `Z` for anything else. Each merge to main is published as a GitHub release tagged `vX.Y.Z`, with the pull request's description as its notes.
* Renovate keeps the pinned actions and images current in one weekly pull request, which merges as a `Z` release with no other change. The zig and cargo-zigbuild versions in the Dockerfile are checksummed and updated by hand.
* Bring in a newer release of the shared CI from the repository root with `copier update -a .github/.copier-ci-answers.yml template`.
