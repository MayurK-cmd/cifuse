# Rule catalog

| Rule | Representative signal |
| --- | --- |
| dependency-conflict | ERESOLVE, ResolutionImpossible |
| lockfile-drift | ERR_PNPM_OUTDATED_LOCKFILE |
| missing-module | ModuleNotFoundError, Cannot find module |
| type-error | TS2322, Rust error[E0308] |
| test-failure | AssertionError, FAIL test/path |
| permission-denied | EACCES, Permission denied |
| network-failure | ECONNREFUSED, ENOTFOUND |
| disk-full | ENOSPC |
| memory-limit | JavaScript heap out of memory |
| command-missing | command not found |
| timeout | TimeoutError |
| generic-error | error:, fatal:, nonzero GitHub exit wrapper |

Rules are evaluated in this order. Add a sanitized positive fixture, a negative example and both language messages when contributing a rule. Keep general wrapper failures visible: a final nonzero exit message may be useful even when a more specific diagnostic also appears.

## missing-module coverage

Python variants covered: `ModuleNotFoundError: No module named '…'` and a bare `No module named …` at line start, plus `ImportError: No module named …` (any `…Error: No module named …` prefix). Variants that are intentionally **not** matched: `ImportError: cannot import name 'X' from 'Y'` (a broken attribute, not a missing module), and mentions of these phrases in ordinary explanatory prose, quoted or not, since only an exception prefix or line start counts. These unsupported variants stay unclaimed rather than guessed.
