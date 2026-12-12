# Structure and Run

## Build, Lint & Test

Prerequisites: **GNU Make**, a **C11** compiler, a **C++17** compiler, **JDK 17+**, **Python 3.10+**, and **PHP 8.1+ CLI** (no external packages or credentials needed).

```sh
make test    # runs make lint + Python unittest, Java StackTest, and PHP search_test.php
make lint    # compiles C/C++/Java with -Werror and checks Python/PHP syntax
make clean   # removes build/
```

`.github/workflows/checks.yml` (**Sample checks**) runs `make test` automatically on `ubuntu-24.04` for every push and pull request.

## Sample Inventory & Commands

| Language | File(s) | Command / Entry Point & Notes |
| --- | --- | --- |
| **Java** | `Stack.java`, `ArrayStack.java`, `LinkedStack.java`, `tests/StackTest.java` | `java -cp build StackTest` after `make` — array-backed (fixed capacity) and linked-list LIFO stacks implementing `Stack<E>` |
| **C++17** | `program19.cpp`, `schedule.cpp`, `schedule.h` | `./build/program19 jobs.list` — offline aircraft maintenance scheduler assigning `aircraft-id required-level duration` triples to earliest available qualified crew (levels 1–3) |
| **C++17** | `reversestring.cpp` | `printf 'hello world\n' | ./build/reversestring` — queue/stack byte-by-byte ASCII string reversal |
| **C11** | `encrypt.c` | `./build/encrypt e LEMON < plain.txt > encoded.txt` (`d` to decode, or `caesar` for shift 4) — classical teaching ciphers only (**not secure encryption**) |
| **Python 3** | `links.py` | `python3 links.py https://example.com/` — emits one JSON object per HTTP(S) link, resolves relative URLs, caps HTML responses at 2 MiB (CLI for authorized pages only) |
| **Python 3** | `zeromean.py` | `python3 zeromean.py data.csv > normalized.csv` — row-wise population z-score normalization for headerless UTF-8 numeric CSVs |
| **PHP 8** | `class_lib.php`, `sefunctions.php`, `tests/search_test.php` | `php tests/search_test.php` — offline search result aggregation (`aggregateSearchResults()`) and evaluation (`SearchEvaluation::evaluate()`) |
| **SQL** | `projectSQLrevised.sql` | Run `@projectSQLrevised.sql` in Oracle SQL*Plus / SQLcl against a fresh disposable schema (automated Python tests verify seed/winner logic in SQLite; Oracle `CUBE` syntax is not exercised by `make test`) |

## Notes on Licensing & History

- There is no repository-wide license grant; the historical Daft connector identified its own license as **PHP License 3.01**.
- Historical legacy SOAP/metasearch integrations are unsupported; see `README.md` for full context.