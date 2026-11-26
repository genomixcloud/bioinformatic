# Bakta on AWS: where the money goes, in percentages

Breakdown of the Bakta profiling run of 2026-11-13 (5 *P. aeruginosa* genomes, 5 × r5.4xlarge On-Demand, `--threads 16`, full database v6.0 on EFS One Zone with Elastic throughput). Run times, data volumes and the technical findings come from [profiling_bakta.md](profiling_bakta.md).

This page gives **no amounts in currency**, only shares and ratios. The unit used throughout:

* **% of a sample** = percentage of what one Bakta sample costs in this run (compute + EFS reads + S3). 100 % = one sample.
* Fixed monthly items (storage) are given in the same unit, so "102 % of a sample per month" means the storage costs about as much each month as one sample.

Scope: EC2 compute and EFS (storage and reads) at On-Demand list prices. Not included: Savings Plans, Reserved Instances, Spot, and scaling to other instance types or thread counts.

## Decision: keep the database in IA

**Priority:** lower cost over speed. A run about 10 minutes slower per sample is acceptable if it is cheaper.

**Decision:** keep the database in EFS Infrequent Access, as it is now ("Transition into Standard: None"). No change to the file system.

| | IA (current) | Standard |
|---|---|---|
| Storage, per month | ~102 % of a sample | up to ~1,357 % of a sample (13.2 × IA, if the whole 189.6 GiB moves) |
| IA read charge | ~20 % of each sample | none |
| Bakta run time | 33:19 median (measured) | estimated 10–15 min shorter (**not measured**) |
| Cheaper when | fewer than ~40–63 samples per month | more than ~40–63 samples per month |

* **IA is cheaper below roughly 40–63 samples a month.** The exact break-even depends on how much faster Standard really is (see [break-even table](#what-keeping-the-database-in-standard-costs)).
* **The price of IA is time.** The database lookups take about 19 of the 33 minutes, and IA's slower reads are the likely main cause ([profiling_bakta.md](profiling_bakta.md)).
* **Batch effect:** Roary waits for the slowest Bakta job, so the slower runs delay the whole batch, not just one sample.
* **The threshold may be lower than 40–63.** The full database is about 64 GB, but the file system holds 203.6 GB. If only the ~60 GiB that Bakta reads moved to Standard, the extra storage would be about 398 % of a sample per month and the break-even about **13–20 samples per month**. The Standard speed-up may also be larger than 10–15 min: the UPS lookups alone take ~16 min at ~35 ms per read, against ~1 ms on Standard. Both points are unmeasured. They don't change the decision, but they lower the volume at which to review it.
* **Review this decision** if volume goes above ~15–20 samples a month, or if the time to finish a batch starts to matter more than cost. Measuring a run with the database in Standard, and `du -sh /mnt/efs/bakta_db/*`, would replace the estimates above.

## Price ratios

From the AWS price list for EU (Ireland): EFS published 2026-11-04, EC2 published 2026-11-14. On-Demand, before tax, Free Tier and discounts. AWS bills "GB" as GiB (2^30 bytes). CloudWatch reports bytes, so the byte counts are converted. Only the ratios between prices are given here.

| Comparison | Ratio |
|---|---|
| EFS One Zone Standard storage vs Infrequent Access storage | Standard is **13.2 ×** IA |
| Reading 1 GB from IA: Elastic Throughput read charge vs IA read charge | 73 % Elastic / 27 % IA (the IA charge adds **37 %** on top of the Elastic charge) |
| EFS transition into IA, per GB | same as the IA read charge |
| EFS Elastic Throughput writes vs reads, per GB | writes are **2.3 ×** reads |
| EFS access from another Availability Zone, per GB | **33 %** of the Elastic read charge, only if the instance is not in the file system's AZ |
| r5d.4xlarge (with NVMe) vs r5.4xlarge, per hour | **+13.5 %** |
| One minute of r5.4xlarge | **0.8 %** of a sample |

## How EFS charges for reads

The file system uses **Elastic throughput**, which charges for every GB read. A GB read from IA pays two charges:

| Charge | Applies to | Share of a Bakta sample |
|---|---|---|
| **Elastic Throughput read charge** | every GB read, in Standard or IA | 54.5 % |
| **IA read charge** | only GBs read from IA | 20.0 % |

* **Moving the database to Standard removes only the IA read charge.** The Elastic charge stays, because Bakta still reads the same ~45 GiB per sample from EFS.
* **Only reading fewer bytes from EFS lowers the Elastic charge:** several samples per instance (the database stays in memory between samples), or a copy of the database on local disk. See [Biggest cost lever](#biggest-cost-lever).
* **Other throughput modes don't charge per GB read.** Provisioned has a fixed monthly fee for the throughput reserved. Bursting gives throughput in proportion to the data stored in Standard, so with the database in IA it may be too slow. **Neither is measured or priced yet.**

## Cost per sample in this run

| Item | How it is worked out | Share of a sample (median) |
|---|---|---|
| Compute (EC2) | r5.4xlarge hourly price × container run time × the job's share of the instance. The job requests 16/16 vCPU and 120/128 GiB, so the share is 100 % | **25.5 %** (24–27 % across the 5 jobs) |
| EFS Elastic Throughput reads | 223.6 GiB read (`TotalIOBytes`) × Elastic read charge | **54.5 %** |
| EFS IA reads | 223.4 GiB read from IA (`DataReadIOBytes`) × IA read charge | **20.0 %** |
| S3 | ~6 MiB in, ~102 MiB out and about 20 requests per sample | < 0.4 % |
| **Total** | | **100 %** |

The five samples cost almost the same: only the compute part varies with run time (about ±6 % of the compute share around the median).

On top of that, EFS storage is fixed at about **102 % of a sample per month** (189.6 GiB in IA), whatever the number of samples.

* **EFS reads cost more than the compute: 74 % of each sample.** Almost all of it is the Diamond stage, which reads ~46.5 GB per job. The Elastic Throughput read charge (54.5 %) applies in Standard and in IA alike. Only a local copy of the database removes it.
* Compute here is the container run time only. The billed instance time also includes boot, image pull and the wait before Batch terminates the instance, so the compute share is a lower bound. **TBD:** instance launch and termination times, and the instance-hours actually billed (Cost Explorer or the Cost and Usage Report).
* The EFS shares are worked out from the CloudWatch byte counts. **TBD:** check them in Cost Explorer for 2026-11-13 (usage types `EU-ETDataAccess-Bytes` and `EU-IADataAccess-Bytes`).
* If the Batch instances run in a different AZ from the file system, each sample costs about **18 % more** (47.5 GB of cross-AZ traffic). **TBD:** the subnets.
* NAT gateway: **TBD** whether S3 traffic goes through a gateway endpoint. With ~110 MB per sample, the effect is small either way.

## What keeping the database in Standard costs

For when to move and which lifecycle settings to use, see [EFS storage class](../efs_storage_class.md).

How the lifecycle works with "Transition into Standard: On first access" and "Transition into IA: 14 days":

* **The first read of a file in IA moves it to Standard.** That read is still billed as an IA read, and that run is still slow. The speed-up starts with the next run.
* **Every read of a file in Standard resets its 14-day timer.** If samples run at least once every 14 days, the files Bakta reads stay in Standard permanently, so **you pay Standard storage all the time** (13.2 × the IA price) and stop paying IA reads.
* **Only the files that are read move.** Files Bakta never reads stay in IA. How much of the 203.6 GB Bakta reads is **TBD** (`du` of the database). It is at least the Diamond databases plus the SQLite database, and at most everything.
* If 14 days pass with no run, the files go back to IA. The transition charge for 189.6 GiB is about 85 % of a sample, and the next run is slow again.
* Setting "Transition into IA" to **None** for this file system gives the same cost as running at least every 14 days, without the risk of falling back to IA.

Extra storage of keeping all 189.6 GiB in Standard: about **+1,254 % of a sample per month** (1,357 % instead of 102 %).

It pays for itself when the saving per sample covers that. The saving is the IA read (20 % of a sample) plus the shorter instance time (0.8 % of a sample per minute). The run-time saving is **not measured yet**, so the table shows several values:

| Run-time saving per sample | Saving per sample | Break-even, all 189.6 GiB in Standard |
|---|---|---|
| 0 min (EFS charges only) | 20 % | 63 samples per month |
| 5 min | 24 % | 53 samples per month |
| 10 min | 28 % | 46 samples per month |
| 15 min | 31 % | 40 samples per month |

Below the break-even, Standard costs more each month. Above it, Standard is cheaper overall. If only part of the database moves to Standard, the extra storage and the break-even drop in proportion. For example, with 100 GiB in Standard: +661 % of a sample per month, break-even 21–33 samples per month.

## Biggest cost lever

The **EFS Elastic Throughput read charge (54.5 % of each sample)** is the largest item, and it doesn't change with the storage class ([why](#how-efs-charges-for-reads)). Two ways to cut it:

* **Several samples per instance (fits the decision to stay in IA).** Each job reads ~46.5 GB of protein database, and it stays in the instance's memory cache (the pseudogene-candidate search re-reads it with almost no EFS traffic). Running 2–3 samples on the same instance, one after another or together, could avoid most of that read for every extra sample: up to **74 % of the cost of each extra sample** in EFS reads (Elastic plus IA), and less instance start-up. **Not measured yet.**
* **A database on local storage** removes the EFS reads entirely. Local storage has its own costs, which the local-disk test should measure. For example, r5d.4xlarge (with NVMe) costs 13.5 % more per hour than r5.4xlarge, about **+3.3 % of a sample** for a 33-minute job, and the database has to be copied onto each new instance.

## Data still needed

1. **Instance-hours actually billed** for the 5 instances (Cost Explorer or the Cost and Usage Report), plus instance launch and termination times. These give the boot, image pull and scale-down time that the container run time leaves out.
2. **EFS charges in Cost Explorer** for 2026-11-13: `EU-ETDataAccess-Bytes`, `EU-IADataAccess-Bytes` and `EU-IATimedStorage-Z-ByteHrs`, to check the shares worked out from CloudWatch.
3. **Database file sizes** (`du -sh /mnt/efs/bakta_db/*`): how much would move to Standard.
4. **Batch subnets vs the EFS AZ:** whether cross-AZ charges apply.
5. **S3 path:** gateway endpoint or NAT gateway.
6. **Run time with the database in Standard** (and on local disk), to replace the assumed savings in the break-even table.
7. **Time and EFS bytes per sample with 2–3 samples per instance**, to measure the cost lever above.
8. **What the extra ~140 GB on the file system is**, beyond the ~64 GB database.
9. **Cost and speed of the Provisioned or Bursting throughput modes**, which have no per-GB read charge (see [How EFS charges for reads](#how-efs-charges-for-reads)).
