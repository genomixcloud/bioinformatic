# Kraken2 on AWS: where the money goes, in percentages

Breakdown of the Kraken2 profiling run of 2026-11-13 (5 *P. aeruginosa* samples, 5 × r5.4xlarge, Kraken2 Standard database, about 103 GiB, on EFS One Zone with Elastic throughput, the same file system as the Bakta database). Run times, data volumes and the technical findings come from [profiling_kraken2.md](profiling_kraken2.md).

This page gives **no amounts in currency**, only shares and ratios. The unit used throughout:

* **% of a sample** = percentage of what one Kraken2 sample costs in this run (compute + EFS reads + S3). 100 % = one sample.
* Fixed monthly items (storage) are given in the same unit.
* Where Bakta and Kraken2 are counted together, **% of a pipeline sample** = percentage of one Bakta sample plus one Kraken2 sample. A Kraken2 sample costs about **1.8 ×** a Bakta sample.

Scope: EC2 compute and EFS (storage and reads) at On-Demand list prices. Not included: Savings Plans, Reserved Instances, Spot, and scaling to other instance types or thread counts.

## Summary

* **EFS reads are 97 % of each sample.** Each sample reads the whole 103 GiB index from EFS. The instance time is under 3 %.
* **The storage class matters less than for Bakta.** Most of the read charge is the Elastic Throughput charge (71 % of a sample), which applies in Standard and in IA alike. Moving the database to Standard would save only the IA part (26 %).
* **The main lever is to read the database once instead of once per sample**, or not to read it from EFS at all: several samples per instance, or a copy on local disk. See [Biggest cost lever](#biggest-cost-lever).
* No decision has been taken. The lifecycle is set per file system, so a storage-class change for Kraken2 also affects Bakta, whose [decision](../bakta/percentages_bakta.md#decision-keep-the-database-in-ia) was to stay in IA. **Counting both tools, the break-even for moving the file system to Standard is about 19 samples per month**, against 40–63 for Bakta alone (see [Both tools together](#both-tools-together)).

## Price ratios

The same price list as the [Bakta breakdown](../bakta/percentages_bakta.md#price-ratios): AWS price list for EU (Ireland), EFS published 2026-11-04, EC2 published 2026-11-14. On-Demand, before tax, Free Tier and discounts. AWS bills "GB" as GiB (2^30 bytes). CloudWatch reports bytes, so the byte counts are converted.

| Comparison | Ratio |
|---|---|
| EFS One Zone Standard storage vs Infrequent Access storage | Standard is **13.2 ×** IA |
| Reading 1 GB from IA: Elastic Throughput read charge vs IA read charge | 73 % Elastic / 27 % IA |
| EFS access from another Availability Zone, per GB | **33 %** of the Elastic read charge, only if the instance is not in the file system's AZ |
| r5d.4xlarge (with NVMe) vs r5.4xlarge, per hour | **+13.5 %** |
| One minute of r5.4xlarge | **0.4 %** of a Kraken2 sample |

Not from that price list, and to be confirmed before relying on them: CloudWatch Logs ingestion (about 19 × the EFS Elastic read charge per GB) and S3 Standard storage (about 1.7 × EFS IA storage per GB-month).

## How EFS charges for reads

The file system uses **Elastic throughput**, which charges for every GB read. A GB read from IA pays two charges:

| Charge | Applies to | Share of a Kraken2 sample |
|---|---|---|
| **Elastic Throughput read charge** | every GB read, in Standard or IA | 71.2 % |
| **IA read charge** | only GBs read from IA | 26.1 % |

* **Moving the database to Standard removes only the IA read charge.** The Elastic charge stays, because Kraken2 still reads the whole ~103 GiB index from EFS for every sample.
* **Only reading fewer bytes from EFS lowers the Elastic charge:** several samples per instance (the index stays in memory between samples), a copy on local disk, or a smaller database. See [Biggest cost lever](#biggest-cost-lever).
* **Other throughput modes don't charge per GB read.** Provisioned has a fixed monthly fee for the throughput reserved. Bursting gives throughput in proportion to the data stored in Standard, so with the database in IA it may be too slow. **Neither is measured or priced yet.**

## Cost per sample in this run

| Item | How it is worked out | Share of a sample (median) |
|---|---|---|
| Compute (EC2) | r5.4xlarge hourly price × run time (Batch `startedAt` → `stoppedAt`), one job per instance. The job requests 16/16 vCPU and 115,000 MiB of the 128 GiB, so the share is 100 % | **2.7 %** (1.8–3.4 % across the 5 jobs) |
| EFS Elastic Throughput reads | 515.8 GiB read (`TotalIOBytes`) × Elastic read charge | **71.2 %** |
| EFS IA reads | 515.8 GiB read from IA (`DataReadIOBytes`) × IA read charge | **26.1 %** |
| S3 | 0.35–0.53 GB of trimmed reads in, a 75–79 KiB report out, a few requests per sample | < 0.3 % |
| **Total** | | **100 %** |

On top of that, the Kraken2 index takes about 103 GiB of the file system's IA storage: **about 31 % of a sample per month**, whatever the number of samples.

* **The cost per sample doesn't depend on the sample.** Every job reads the same 103 GiB, so the EFS charge is the same for a small or a large read set. Only the compute part varies, with the run time (4:26–8:10).
* **Not included above: CloudWatch Logs.** The Kraken2 command has no `--output`, so every read pair is printed to stdout and goes to CloudWatch Logs ([profiling](profiling_kraken2.md#wrapper-issues-reported-not-fixed)). **Measured:** 535.8 MB (0.50 GiB) and 1.85 million events reached the log group for the 5 jobs, so about **+1.4 % per sample** in ingestion, plus storage while the logs are kept. Probably not all the lines arrived: with every read pair logged it would be at least 0.27 GiB per sample and **at least +3.4 % per sample**.
* Compute here is the container run time only. The billed instance time also includes boot, image pull and the wait before Batch terminates the instance, so the compute share is a lower bound. **TBD:** the instance-hours actually billed (Cost Explorer or the Cost and Usage Report).
* The EFS shares are worked out from the CloudWatch byte counts. **TBD:** check them in Cost Explorer for 2026-11-13 (usage types `EU-ETDataAccess-Bytes`, `EU-IADataAccess-Bytes` and `EU-IATimedStorage-Z-ByteHrs`). The Bakta run on the same day used the same file system, so separate the two by hour.
* If the Batch instances run in a different AZ from the file system, each sample costs about **24 % more** (103.2 GiB of cross-AZ traffic). **TBD:** the subnets.

## What keeping the database in Standard costs

For when to move and which lifecycle settings to use, see [EFS storage class](../efs_storage_class.md).

The lifecycle works as described in the [Bakta breakdown](../bakta/percentages_bakta.md#what-keeping-the-database-in-standard-costs). Two things are different for Kraken2:

* **Kraken2 reads every byte of its index on every run**, so with "Transition into Standard: On first access", the whole 103 GiB would move to Standard after the first run.
* **The setting applies to the whole file system**, so the files Bakta reads would move too. To decide for Kraken2 alone, its database needs its own file system.

For the Kraken2 index alone (103.2 GiB): extra storage **+386 % of a sample per month** (418 % instead of 31 %).

The saving per sample is the IA read (26 % of a sample) plus the shorter run time (0.4 % of a sample per minute of r5.4xlarge). The run-time saving is **not measured**. With one sequential reader, the read rate is probably set by the read-ahead window ÷ latency ([profiling](profiling_kraken2.md#what-this-shows)), so Standard's lower latency could shorten the load. Not measured:

| Run-time saving per sample | Saving per sample | Break-even |
|---|---|---|
| 0 min (EFS charges only) | 26 % | 15 samples per month |
| 2 min | 27 % | 14 samples per month |
| 4 min | 28 % | 14 samples per month |

Even above the break-even, Standard leaves the Elastic Throughput read charge, 71 % of each sample. The options below cut more.

### Both tools together

The lifecycle is set per file system, and every pipeline sample runs both Bakta and Kraken2 on it. The [Bakta break-even](../bakta/percentages_bakta.md#what-keeping-the-database-in-standard-costs) (40–63 samples per month) charged the whole 189.6 GiB to Standard but counted only Bakta's savings. Counting both, in % of a pipeline sample (one Bakta + one Kraken2 sample):

| | Value |
|---|---|
| Extra storage, whole file system (189.6 GiB) in Standard | **+453 % of a pipeline sample per month** |
| Saving per sample (EFS charges only, 0 min faster) | Bakta IA reads + Kraken2 IA reads = **24 % of a pipeline sample** |
| **Combined break-even** | **about 19 samples per month** |

That is well below Bakta's 40–63. **The [Bakta decision](../bakta/percentages_bakta.md#decision-keep-the-database-in-ia) to stay in IA should be reviewed with both tools counted.** Any run-time saving lowers the break-even further.

## Biggest cost lever

The **EFS read charges (97 % of each sample)** come from reading the whole index for every sample ([how EFS charges for reads](#how-efs-charges-for-reads)). Three ways to cut them, all **not measured yet**:

| Option | What changes | Effect on cost per sample | What it costs |
|---|---|---|---|
| **Several samples per instance, one EFS read** (2–3 samples one after another inside one job on an r5.8xlarge, without `--memory-mapping`, which is slower in our setup) | The page cache keeps the index between runs, so it is read from EFS once per instance instead of once per sample | Saves up to **97 % of the cost of every extra sample** on the same instance, plus most of the load time | r5.8xlarge (256 GiB) instead of r5.4xlarge, with a job memory request of ≈215 GiB: the container's memory limit counts the page cache, and the cache and the process each need ~103 GiB. Separate jobs share the cache only through a shared (host) NFS mount. The r5.8xlarge hourly price is twice the r5.4xlarge (**to confirm** in the price list) |
| **Copy in S3, loaded to local NVMe** (e.g. r5d.4xlarge) | No EFS reads. Reads from S3 in the same region have no per-GB charge **if S3 is reached through a gateway endpoint**. Through a NAT gateway, about 1.6 × the EFS Elastic read charge per GB, so each copy would cost about **115 % of a sample**, more than the EFS read charge it replaces (to confirm) | Saves about **97 % per sample** | r5d.4xlarge costs 13.5 % more per hour. Keeping 103 GiB in S3 Standard is about 55 % of a sample per month. The copy time per instance needs to be measured |
| **Smaller database** (Standard-16, 14.9 GiB) | 7 times fewer bytes read per sample | Read charges fall by about **86 %**, to about 14 % of today's cost per sample | Lower sensitivity, a different release, and results no longer comparable with earlier runs or partner laboratories. Needs validation against Standard on real samples. It also fits a much smaller instance |

For comparison, the same lever for Bakta is worth up to 74 % of each extra Bakta sample ([percentages_bakta.md](../bakta/percentages_bakta.md#biggest-cost-lever)). With both tools on the same file system, a batch of 5 samples split about **64 % Kraken2 / 36 % Bakta**, and about **89 %** of the whole batch was EFS reads.

## Data still needed

1. **Instance-hours actually billed** for the 5 instances.
2. **EFS charges in Cost Explorer** for 2026-11-13, split by hour from the Bakta run: `EU-ETDataAccess-Bytes`, `EU-IADataAccess-Bytes`, `EU-IATimedStorage-Z-ByteHrs`.
3. ~~CloudWatch Logs volume~~: measured (535.8 MB for 5 jobs). Still needed: the current CloudWatch Logs price.
4. **Batch subnets vs the EFS AZ:** whether cross-AZ charges apply.
5. **Run time with the database in Standard, on local disk, and from the page cache (second sample on r5.8xlarge)**, to replace the estimates above.
6. **Time and EFS bytes per sample with 2–3 samples per instance.**
7. **S3 path:** gateway endpoint or NAT gateway (decides whether the S3 → NVMe option has a per-GB charge).
8. **Cost and speed of the Provisioned or Bursting throughput modes**, which have no per-GB read charge (see [How EFS charges for reads](#how-efs-charges-for-reads)).
