# Copier template maintenance

<!--
SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception
-->

This repository is generated from the Beman exemplar Copier template and is kept in sync with
`copier update`. It replaces the older manual process of copying exemplar changes across by hand
(the historical `Exemplar updates since <date>` commits).

## Running an update

The template lives on the `copier-extended` branch of a fork; `bemanproject/exemplar` main does not
carry `copier.yml` yet. `copier-extended` is the upstream `copier` branch plus this project's
preferred developer tooling (see below), so **always pass the ref** — without it Copier looks for
the latest PEP 440 tag and picks up the wrong tree.

```shell
uvx --from copier copier update --trust --vcs-ref copier-extended
```

`copier-extended` must never be rebased, only merged into — Copier records template commit hashes
in `.copier-answers.yml`. See `BRANCH-POLICY.md` on that branch. To pull upstream changes through:
merge `main` into `copier`, then `copier` into `copier-extended`, then run the update above.

## What `copier-extended` adds

Purely additive on top of the upstream `copier` branch:

* `Makefile` — `uv`-driven build workflow, coverage, and git-subtree targets for infra
* `pyproject.toml` — pinned dev tooling (cmake, clang-format, gcovr, pre-commit)
* `cmake/` — per-compiler-version toolchain files (GCC 12–16, Clang 16–22) for the Makefile
  workflow. This is a *separate* set from `infra/cmake/`, which is what `CMakePresets.json` uses;
  both are expected to coexist.
* `.github/workflows/` — CodeQL, OSSF Scorecard, and Doxygen GitHub Pages publishing, plus
  `.yamllint`
* A `process_coverage` CMake target driven by `cmake/gcovr.cfg.in`

## Deliberate divergences from the template

Copier does not persist `--exclude` patterns, so an update will re-offer some of the files below.
Re-declining them is expected, not an oversight.

* **C++ modules scaffolding is declined.** The template ships `config.hpp`,
  `config_generated.hpp.in`, `<project>.cppm`, and turns `<project>.hpp` into a dispatch header that
  either imports the module or includes the real implementation header. Here `cstring_view.hpp` *is*
  the real library header, so adopting that layout is a library design change, not template
  bookkeeping. Consequently `CMakeLists.txt`, `include/beman/cstring_view/CMakeLists.txt`,
  `tests/beman/cstring_view/CMakeLists.txt`, `examples/CMakeLists.txt`, `port/portfile.cmake.in`,
  and `port/vcpkg.json.in` all omit the template's `BEMAN_CSTRING_VIEW_USE_MODULES` wiring.
* **`.github/workflows/ci_tests.yml` is tailored.** C++17 is dropped from the main matrix and a
  separate `build-and-test-cpp17` job exercises `BEMAN_CSTRING_VIEW_CPP17_MODE=on`. The template's
  matrix has neither, and its extra rows only exist to cover modules builds.
* **`.beman-tidy.yaml` keeps `disabled_rules: []`.** The template disables four rules; two are
  needed only for the modules build, and this project already satisfies the other two
  (`readme.implements`, `release.godbolt_trunk_version`).
* **`.pre-commit-config.yaml` keeps `--require-all`** on the beman-tidy hook.
* **`infra/` is not managed by Copier.** It is a `beman-submodule` vendored tree; update it with the
  beman-submodule tooling rather than from the template, whose copy can lag behind
  `bemanproject/infra`.
* **`README.md`, `docs/`, and `papers/`** are project content and always win over template output.
