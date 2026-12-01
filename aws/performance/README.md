# Performance

Benchmarks of the tools running on AWS. Each tool folder holds:

- `results/` - raw benchmark output (run times, memory, instance type).
- `graphs/` - charts made from the results.

![Where the time goes](where_the_time_goes.png)

**In both tools the bottleneck is reading the database from EFS, not the CPU.** First run: 5 *P. aeruginosa* samples, 2026-11-13.

| Tool | Median per sample | Main finding | Details |
|---|---|---|---|
| [Kraken2](kraken2) | 6:34 | 92–95 % of the job is loading the ~103 GiB database; classification ~10 s | [profiling](kraken2/profiling_kraken2.md) · [cost](kraken2/percentages_kraken2.md) |
| [Bakta](bakta) | 33:19 | 57 % is SQLite lookups with the CPU almost idle; ~76 % with the Diamond scan | [profiling](bakta/profiling_bakta.md) · [cost](bakta/percentages_bakta.md) |

Shared by both tools:

- [EFS storage class](efs_storage_class.md) - when to move the databases from IA to Standard, and how.
- [Data still needed](data_still_needed.md) - measurements still missing from the cost breakdowns.
