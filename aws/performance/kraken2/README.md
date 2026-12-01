# Kraken2 performance on AWS

- [Profiling](profiling_kraken2.md) - where the time goes, and what limits it.
- [Cost in percentages](percentages_kraken2.md) - what each sample costs, and the IA vs Standard break-even with Bakta.
- `results/` - raw benchmark output.
- `graphs/` - charts made from the results.

Key findings (5 samples, Standard DB on EFS, 16 threads):

- Median 6:34 per job; 92–95 % of it is loading the ~103 GiB database.
- Classification takes ~10 s; ~1 of 16 vCPUs is busy during the load.
- Every sample reads the whole database from EFS again.
- Memory headroom is small: ~9 GiB left under the 112.3 GiB request.
