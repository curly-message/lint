## Benchmark of curly-message-lint

Node v24.22.3, linux x64. A time is per run: the median of 20 samples, and the range of the samples without their fastest and slowest quarter.

| Row | Kind | 1.0.1 | |
|---|---|--:|---|
| the wheel | size | 485,923 B |  |
| the sdist | size | 77,800 B |  |
| curly-lint: the command, installed | size | 1,175,952 B |  |
| files in the wheel | count | 7 |  |
| curly-lint: a report of 20 000 findings, written to a regular file | time | 40.1 ms (39.8 ms–41 ms) |  |
| curly-lint: 5 000 messages in two locales, beside a file of a third that is not JSON | time | 63.2 ms (62.9 ms–63.4 ms) |  |

Passed; nothing was compared.
