# Contributing to Meh

Contributions, bug reports, tests, benchmarks, and documentation fixes are welcome across the `meh-project` repositories:

* [`meh`](https://github.com/meh-project/meh) — compiler, runtime, standard library, and tools
* [`meh-docs`](https://github.com/meh-project/meh-docs) — language specification, guides, and standard library reference
* [`meh-tests`](https://github.com/meh-project/meh-tests) — extended test suite
* [`meh-bench`](https://github.com/meh-project/meh-bench) — benchmarks
* [`meh-bootstrap`](https://github.com/meh-project/meh-bootstrap) — frozen bootstrap compiler (issues welcome; pull requests are not accepted)

## Guidelines

* **Keep changes focused:** Prefer small, self-contained patches over sweeping refactors.
* **Match the style:** Follow the existing Meh formatting (tabs for indentation) and module conventions.
* **Test your changes:** Run the relevant compiler, stdlib, or tool checks before opening a pull request.
* **Keep binaries out of commits:** Do not commit compiled binaries, archives, or generated `build/`/`dist/` artefacts.
