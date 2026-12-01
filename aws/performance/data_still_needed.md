# Data still needed

Measurements and checks still missing from the cost breakdowns ([Bakta](bakta/percentages_bakta.md), [Kraken2](kraken2/percentages_kraken2.md)) and the [EFS storage-class guide](efs_storage_class.md). Until they are done, the related figures are estimates.

The technical open questions from each run are in the profiling files: [Bakta, section 10](bakta/profiling_bakta.md#10-open-questions-and-data-still-needed) and [Kraken2, section 10](kraken2/profiling_kraken2.md#10-open-questions-and-data-still-needed).

## Both tools

1. **Instance-hours actually billed** for the Bakta and Kraken2 instances (Cost Explorer or the Cost and Usage Report), plus instance launch and termination times. They give the boot, image pull and scale-down time that the container run time leaves out.
2. **EFS charges in Cost Explorer** for 2026-11-13: `EU-ETDataAccess-Bytes`, `EU-IADataAccess-Bytes` and `EU-IATimedStorage-Z-ByteHrs`, to check the shares worked out from CloudWatch. Both runs used the same file system on the same day, so split them by hour.
3. **Batch subnets vs the EFS Availability Zone:** whether cross-AZ charges apply.
4. **S3 path:** gateway endpoint or NAT gateway. For Kraken2 this also decides whether the S3 → NVMe option has a per-GB charge.
5. **Run time with the databases in Standard**, to replace the assumed savings in the break-even tables and see how much the threshold drops.
6. **Time and EFS bytes per sample with 2–3 samples per instance**, to measure the main cost lever for both tools.
7. **Cost and speed of the Provisioned or Bursting throughput modes**, which have no Elastic per-GB read charge (see [How EFS charges for reads](bakta/percentages_bakta.md#how-efs-charges-for-reads)).
8. **What the remaining ~27 GiB on the file system is**, besides the Bakta database and the Kraken2 index (see [What the file system holds](efs_storage_class.md#what-the-file-system-holds)).

## Bakta

1. **Database file sizes** (`du -sh /mnt/efs/bakta_db/*`): how much Bakta actually reads, and so how much would move to Standard.
2. **Run time with the database on local disk.**

## Kraken2

1. **Run time with the index on local disk, and from the page cache** (second sample on an r5.8xlarge).
2. **The current CloudWatch Logs price.** The log volume is measured (535.8 MB for 5 jobs).
