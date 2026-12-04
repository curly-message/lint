## Benchmark of @curly-message/lint

Node v24.22.3, linux x64. A time is per run: the median of 20 samples, and the range of the samples without their fastest and slowest quarter.

| Row | Kind | 1.0.1 | |
|---|---|--:|---|
| dist/*.js | size | 525,727 B |  |
| dist/*.js, gzipped | size | 208,094 B |  |
| dist/index.js and the chunks it imports | size | 523,760 B |  |
| catalogue reads: linting 1 000 messages in two locales | count | 4,067 |  |
| curly-lint: file system calls, a pattern over a tree with links | count | 114 |  |
| curly-lint: file system calls, a directory given as it is, over the same tree | count | 105 |  |
| curly-lint: a report of 20 000 findings, written to a regular file | time | 186 ms (182 ms–212 ms) |  |
| curly-lint: 5 000 messages in two locales, beside a file of a third that is not JSON | time | 175 ms (172 ms–178 ms) |  |
| lintMessage: one message, in a process that loads the library for it | time | 35.3 ms (34.2 ms–36.4 ms) |  |
| lintMessage: five catalogue messages, with their locale | time | 30.8 µs (30.6 µs–31 µs) |  |
| lintMessage: 20 000 unclosed placeholders | time | 7.08 ms (6.34 ms–7.5 ms) |  |
| lintMessage: a selection of 20 000 options | time | 6.5 ms (6.49 ms–6.52 ms) |  |
| lintCatalogue: 20 000 placeholders and a plural of 40 000 keys, in two locales | time | 86.7 ms (86.2 ms–89.1 ms) |  |
| lintCatalogue: 1 000 messages in two locales | time | 11.8 ms (11.4 ms–12.4 ms) |  |
| lintCatalogue: 10 000 messages in two locales | time | 120 ms (119 ms–124 ms) |  |
| lintCatalogue: 5 000 messages under each of two spellings of one locale | time | 45.8 ms (45.6 ms–46.3 ms) |  |
| readCatalogue: 10 000 messages of JSON | time | 23.6 ms (22.7 ms–25.8 ms) |  |

Passed; nothing was compared.

The core was compiled by rustc 1.100.1 (20ddd0171 2026-11-25).
