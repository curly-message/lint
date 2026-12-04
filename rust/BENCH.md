## Benchmark of curly-message-lint

Node v24.22.3, linux x64. A time is per run: the median of 20 samples, and the range of the samples without their fastest and slowest quarter.

| Row | Kind | 1.0.1 | |
|---|---|--:|---|
| curly-message-lint.crate | size | 72,185 B |  |
| curly-lint: the command, stripped | size | 1,153,176 B |  |
| curly-lint, gzipped | size | 461,922 B |  |
| crates: the linter's dependency tree | count | 3 |  |
| crates: the linter's dependency tree without cldr | count | 3 |  |
| curly-lint: a report of 20 000 findings, written to a regular file | time | 40.1 ms (39.7 ms–40.6 ms) |  |
| curly-lint: 5 000 messages in two locales, beside a file of a third that is not JSON | time | 63.3 ms (63 ms–63.6 ms) |  |
| command: host calls, a pattern over three locales of three namespaces of three files | count | 42 |  |
| command: host calls, a directory given as it is, over the same tree | count | 46 |  |
| lint_message: five catalogue messages, with their locale, 1000 times | time | 14.9 ms (14.8 ms–15 ms) |  |
| lint_message: 20 000 unclosed placeholders | time | 3.77 ms (3.75 ms–3.79 ms) |  |
| lint_message: a selection of 20 000 options | time | 7.3 ms (6.99 ms–7.54 ms) |  |
| lint_message: nested 250 levels, 10 times | time | 898 µs (888 µs–925 µs) |  |
| lint_entries: 1 000 messages in two locales | time | 8.53 ms (8.51 ms–8.62 ms) |  |
| lint_entries: 5 000 messages under each of two spellings of one locale | time | 37.4 ms (37.1 ms–37.9 ms) |  |
| read_catalogue: a file of 1 000 messages, 10 times | time | 5.86 ms (5.84 ms–5.87 ms) |  |

Passed; nothing was compared.
