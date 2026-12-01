# EFS storage class: when to move the databases to Standard

Bakta and Kraken2 read their databases from the same EFS file system. Today all of it is in **Infrequent Access (IA)**. This page explains when moving to **Standard** is worth it, and how to do it. The numbers come from [percentages_bakta.md](bakta/percentages_bakta.md) and [percentages_kraken2.md](kraken2/percentages_kraken2.md).

## When to move

**Standard becomes cheaper than IA at about 19 samples a month or more.** That is the break-even, without counting any run-time saving. The current decision is still IA (see below). Moving earlier can make sense if finishing a batch faster matters more than cost.

* **Standard storage costs 13.2 × IA.** That adds a fixed amount every month.
* **In return, each sample stops paying the IA read charge:** about 20 % of the cost of a Bakta sample and 26 % of a Kraken2 sample.
* **At about 19 samples a month the savings cover the extra storage.** Below that, IA is cheaper.
* **Both tools count together.** They share one lifecycle setting, because it applies to the whole file system. Files still move one by one, when they are read.

The threshold could be lower:

* **Faster runs.** If Standard also shortens the runs (likely, **not measured**), you save instance time as well.
* **Less data moving.** Only the files that are read move to Standard (see below). If that is Kraken2's ~103 GiB index plus the ~60 GiB that Bakta is estimated to read, the break-even drops to about 16–17 samples a month (estimate, not measured).

The current [Bakta decision](bakta/percentages_bakta.md#decision-keep-the-database-in-ia) is to stay in IA. It uses 40–63 samples a month as its threshold, which counts only Bakta's savings. With both tools counted the threshold is about 19, so **that decision should be reviewed** ([Both tools together](kraken2/percentages_kraken2.md#both-tools-together)).

Moving to Standard removes only the IA read charge. The larger Elastic Throughput read charge stays (see [How EFS charges for reads](bakta/percentages_bakta.md#how-efs-charges-for-reads)).

## What the file system holds

All of it is in IA today. The lifecycle setting applies to the whole file system, so the break-even figures above count all of it.

| Content | Size | Share of the file system |
|---|---|---|
| Bakta database v6.0 | ~59.6 GiB (~64 GB) | ~31 % |
| Kraken2 Standard index | ~103.2 GiB | ~54 % |
| Not identified yet | ~27 GiB | ~14 % |
| **Total** | **189.6 GiB (203.6 GB)** | **100 %** |

Its storage costs about 102 % of a Bakta sample, or 58 % of a Kraken2 sample, per month.

## How EFS moves files

EFS can't be switched to Standard in one go. The file system's lifecycle policy has two settings:

**1. "Transition into Standard: On first access"**

* **Nothing moves when you change the setting.** A file moves to Standard the first time it is read.
* **The first run after the change is still slow** and still pays the IA read charge. The speed-up starts from the second run.
* **Only the files that are read move.** Kraken2 reads its whole index, so all ~103 GiB moves after one run. Bakta moves only the files it uses.

**2. "Transition into IA: N days since last access"**

* **Each read resets a file's timer.** If samples run more often than every N days, the files stay in Standard.
* **If N days pass with no run, the files go back to IA.** You pay the transition charge, and the next run is slow again.

## What to set if you move

| Setting | Value |
|---|---|
| Transition into Standard | **On first access** |
| Transition into IA | Longer than your longest gap between runs (for example 30 or 60 days instead of 14), or **None** so files never go back to IA |

* **Treat the first run as a warm-up.** It costs the same as today. The saving starts after it.
* **You can force the move for Kraken2** by reading its index once (for example with a script that reads every file). It saves nothing: it costs about the same as the warm-up run (about 97 % of a Kraken2 sample). It only makes the first real sample fast.
* **Don't do that for the whole Bakta database.** It would also move files Bakta never reads, and you would pay Standard storage for them.

## Still to measure

See [data_still_needed.md](data_still_needed.md).
