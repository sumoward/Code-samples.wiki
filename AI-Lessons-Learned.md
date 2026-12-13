# AI & Agent Lessons Learned (Code Samples)

This page records what we learned about working with AI and autonomous coding agents while refreshing **Code Samples** (`sumoward/Code-samples`).

## How AI & Agents Interacted with Legacy Multi-Language Coursework

- **Strict compiler flags expose decades-old UB and warnings:** Turning on `-std=c11 -Wall -Wextra -Wpedantic -Werror`, `-std=c++17`, and `javac -Xlint:all -Werror` inside a single `Makefile` gave agents an objective bar for modernizing legacy coursework without changing original algorithms.
- **Offline SQLite validation replaces missing database servers:** Validating Oracle SQL seed/query samples against local SQLite inside `tests/test_samples.py` kept `make test` fast, deterministic, and completely offline.
- **Uniform `make test` / `make lint` entrypoints beat per-language instructions:** Wrapping C, C++, Java, Python, PHP, and SQL checks behind one `Makefile` let both humans and agents verify all six languages with a single command.

## Verification Boundaries

- **Syntax/logic modernization vs. historical fidelity:** When refreshing older academic code, agents can easily over-refactor and erase the original learning context. Explicitly scoping changes to compiler safety, offline testability, and clear documentation kept the archive authentic.

## Practical Takeaways

- **Give polyglot repos a single top-level `Makefile`:** One `make test` and `make lint` target eliminates guesswork across toolchains.
- **Keep historical code honest:** Document deprecated external integrations rather than faking live APIs or deleting context.
- **Use `-Werror` when modernizing legacy C/C++/Java:** Compiler warnings are the fastest way to catch signedness, uninitialized-variable, and raw-type issues.
