# Bakta performance on AWS

- [Profiling](profiling_bakta.md) - where the time goes, stage by stage, and what limits each stage.
- [Cost in percentages](percentages_bakta.md) - what each sample costs, and the IA vs Standard decision.
- `results/` - raw benchmark output.
- `graphs/` - charts made from the results.

Key findings (5 genomes, full DB on EFS, 16 threads):

- Median 33:19 per genome, using ~2.4 of 16 vCPUs on average.
- 57 % of the run is SQLite database lookups; the two UPS lookup steps alone are 47 %.
- With the Diamond search (19 %, ~46.5 GB read per job), ~76 % of the run reads the database from EFS.
- The whole database is in EFS Infrequent Access.
