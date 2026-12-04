## Benchmark of github.com/curly-message/lint-go

Node v24.22.3, linux x64. A time is per run: the median of 20 samples, and the range of the samples without their fastest and slowest quarter.

| Row | Kind | 1.0.2 | |
|---|---|--:|---|
| the module zip | size | 2,770,225 B |  |
| curly-lint: the launcher, installed | size | 3,949,691 B |  |
| modules the launcher is built from | count | 1 |  |
| curly-lint: --help, the command kept already | time | 2.86 ms (2.83 ms–2.9 ms) |  |
| curly-lint: a report of 20 000 findings, written to a regular file | time | 41.9 ms (41.4 ms–43.4 ms) |  |
| curly-lint: 5 000 messages in two locales, beside a file of a third that is not JSON | time | 66.8 ms (65.6 ms–67.5 ms) |  |

Passed; nothing was compared.
