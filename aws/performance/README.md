# Performance

Benchmarks of the tools running on AWS. Each tool folder holds:

- `results/` - raw benchmark output (run times, memory, instance type).
- `graphs/` - charts made from the results.

Tools:

- [Bakta](bakta)
- [Kraken2](kraken2)

Shared by both tools:

- [EFS storage class](efs_storage_class.md) - when to move the databases from IA to Standard, and how.
- [Data still needed](data_still_needed.md) - measurements still missing from the cost breakdowns.
