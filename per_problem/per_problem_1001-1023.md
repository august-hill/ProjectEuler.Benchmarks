# Per-Problem Detail — Problems 1001–1023 (Frontier, 3 langs)

⬅ [Back to RESULTS](../RESULTS.md)

Minimum internal time per fresh-process invocation (magnitude-adaptive
samples, METHODOLOGY.md §3), one row per problem, one column per language
in tier-1 display order (native → managed → interpreted).

| Problem | C++ | Rust | Go |
|---------|----:|----:|----:|
| **p1001** | 1.23 s | 574.12 ms | 1.24 s |
| **p1002** | 21.52 ms | 24.55 ms | 29.13 ms |
| **p1003** | 693.01 ms | 383.65 ms | 1.26 s |
| **p1004** | 70.90 ms | 68.95 ms | 72.80 ms |
| **p1005** | 750.7 µs | 1.17 ms | 1.13 ms |
| **p1006** | 15.19 ms | 15.11 ms | 75.23 ms |
| **p1007** | 2.22 s | 2.47 s | 2.57 s† |
| **p1008** | 885.30 ms | 840.81 ms | 836.39 ms |
| **p1009** | 49.4 µs | 148.9 µs | 538.3 µs |
| **p1010** | 247.14 ms | 1.29 s | 524.24 ms |
| **p1011** | 254.05 ms | 130.06 ms | 270.25 ms |
| **p1012** | 1.71 s | 1.11 s | 488.09 ms |
| **p1013** | 35.8 µs | 28.5 µs | 58.2 µs |
| **p1014** | 12.9 µs | 14.8 µs | 16.0 µs~ |
| **p1015** | 436.44 ms | 1.53 s | 280.45 ms |
| **p1016** | 2.42 s | 682.42 ms | 909.40 ms |
| **p1017** | 3.6 µs~ | <1 µs | 12.0 µs~ |
| **p1018** | 1.07 s | 1.03 s | 45.09 s |
| **p1019** | 952.57 ms | 210.67 ms | 116.30 ms |
| **p1020** | 3.1 µs~ | 24.0 µs | 88.1 µs |
| **p1021** | 285.62 ms | 102.13 ms | 63.45 ms |
| **p1022** | 13.2 µs | 134.8 µs | 83.0 µs |
| **p1023** | 85.66 ms | 259.32 ms | 171.53 ms |

> † — *no corroboration*: no two samples agreed within 5% even at the cell's full sample count. Diagnostic only — the reported minimum still stands; it flags a disturbed measurement environment worth re-benching (METHODOLOGY.md §3).

> ~ — *wide spread*: observed samples span more than 3× the reported figure. Since noise here is one-sided and the reported figure is the MINIMUM, a wide spread does not make the number too high — it means the machine was disturbed at some point while that cell was sampled. The threshold is calibrated to the sampling schedule, because observing more samples mechanically widens min..max (METHODOLOGY.md §3b).

⬅ [Back to RESULTS](../RESULTS.md)
