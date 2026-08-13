# Copier template maintenance

<!--
SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception
-->

This repository is generated from the Beman exemplar Copier template and is kept in sync with
`copier update`. It replaces the older manual process of copying exemplar changes across by hand
(the historical `Exemplar updates since <date>` commits).

## Running an update

The template currently lives on the `copier` branch of a fork; `bemanproject/exemplar` main does not
carry `copier.yml` yet.

```shell
uvx --from copier copier update --trust --vcs-ref copier
```

Once the `copier` branch merges into `bemanproject/exemplar` main, change `_src_path` in
`.copier-answers.yml` to `https://github.com/bemanproject/exemplar.git` and drop `--vcs-ref`.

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
