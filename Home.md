Welcome to the Code-samples wiki!
# Code Samples — Wiki

Welcome to the documentation Wiki for **Code Samples**, Brian Ward's computer science master's coursework refreshed into standalone, zero-credential examples across **C11, C++17, Java 17+, Python 3.10+, PHP 8.1+, and Oracle SQL**.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — revisiting foundational data structures, scheduling simulations, ciphers, search evaluation, and relational schemas with modern strict compiler checks and offline unit tests.

## Quick Navigation

- **[Structure and Run](Structure-and-Run)** — Every sample file (`Makefile`, Java stacks, C++ scheduler & string reversal, C ciphers, Python utilities, PHP search evaluation, Oracle SQL), `make test` / `make lint`, and CI checks

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Modernizing polyglot CS coursework with strict compiler flags and zero-dependency offline tests

## What Was Explored Here

- Refreshing multi-language CS coursework with strict warning-as-error compilation (`-std=c11 -Wall -Wextra -Wpedantic -Werror`, `-std=c++17`, `javac -Xlint:all -Werror`)
- Keeping every automated check (`make test`) completely offline via `tests/StackTest.java`, `tests/search_test.php`, and `tests/test_samples.py` (checking SQL seed data in SQLite without external services)
- Documenting historical PHP integrations cleanly while keeping active samples self-contained