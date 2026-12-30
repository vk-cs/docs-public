# Backup configuration best practices {params[number=1;position=prefix;anchor=backup-best-practices]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Backup is not just insurance against data loss, but also a key element of business continuity strategy.

Proper backup settings help you:

- reliably restore data at any time;
- optimize data storage costs through flexible strategies;
- automate processes, eliminating the human factor.

You can also [additionally reduce backup costs](#backup-cost-manage) by optimizing the Cloud Backup service settings.

Backup configuration best practices involve a 4-step approach:

1. [Determining data criticality](#backup-categorization).
2. [Configuring backups for critical data](#backup-critical-data).
3. [Configuring backups for non-critical data](#backup-noncritical-data).
4. [Testing data recovery](#backup-recovery-test).

## 1. Determining data criticality {params[number=1.1;position=prefix;anchor=backup-categorization]}

Before configuring backups, divide your data into two categories:

- Critical — data whose loss would disrupt business operations. Such data includes, for example, accounting system databases, infrastructure settings, financial transactions.
   For such data, define:

  - *RPO* (Recovery Point Objective) — the maximum acceptable level of data loss (for example, data for the last 15 minutes).
  - *RTO* (Recovery Time Objective) — the time within which data must be restored (for example, 1 hour).

- Non-critical — data that can be recovered without using backups or that does not significantly affect business operations. Such data includes, for example, temporary files, logs, test environments.

Dividing data into critical and non-critical allows you to save resources by using different backup and retention settings for more valuable and less valuable data.

## 2. Configuring backups for critical data {params[number=1.2;position=prefix;anchor=backup-critical-data]}

<info>


Working with backup plans and managing backups is described in detail in the [step-by-step instructions](../../instructions#backup-instructions).

</info>

For critical data, maximum safety and the ability to restore such data to a specific point in time are important, so use both full and incremental backups, as well as a long-term data retention strategy.

For maximum protection of critical data, use:

- Automatic copies:

  - Full backups — created once a week or more often if needed.
  - Incremental copies — created daily. Incremental copies contain only the files that have changed since the last backup. This saves space and allows you to restore data to the desired point in time.

- The *GFS strategy* (Grandfather-Father-Son) for long-term data retention. Recommended retention periods:

  - Weekly copies — 4 weeks.
  - Monthly copies — 12 months.
  - Yearly copies — 5 years (for example, for compliance checks).


### Database backup specifics {params[number=1.2.1;position=prefix;anchor=backup-critical-data-db]}

Data in a DB is constantly updated, so it is important to be able to restore it to a specific point in time. For this, recovery is performed not only for DB files, but also for the latest transactions.

For DBMSs (PostgreSQL, MySQL, etc.), the following are important:

- *Point-in-Time Recovery* (PITR) — a mechanism for restoring a database to a specific point in time with second-level precision. It is available and especially important for PostgreSQL, which uses the transaction log (WAL).
- Storing transaction logs — a mandatory requirement for PITR.
- Copy frequency — for high-load DBs, create incremental copies every 3 hours.

[Create](../../instructions/create-backup-plan#backup-plan-create-db) a plan for a DBMS with incremental copying and retention according to the [GFS strategy](../gfs-backup#backup-gfs). [Create a PITR plan](../../instructions/point-in-time-recovery-pitr#backup-pitr) for PostgreSQL to minimize losses and speed up recovery.

## 3. Configuring backups for non-critical data {params[number=1.3;position=prefix;anchor=backup-noncritical-data]}

<info>


Working with backup plans and managing backups is described in detail in the [step-by-step instructions](../../instructions#backup-instructions).

</info>

For non-critical data, you can use more economical backup and retention strategies, slightly reducing the reliability and speed of data recovery from a backup.

To save resources:

- Use the [backup limit strategy](../forward-incremental#backup-forward-incremental) — when the limit is exceeded, old copies will be deleted automatically. It is optimal to keep at least 3 full copies at a time.
- Use incremental copies — they take up less space, but recovering data from such a copy will take longer.

[Create](../../instructions/create-backup-plan#backup-plan-create-db) a plan with incremental copying and, when creating it, limit the number of full copies to reduce costs while retaining as much data as possible.

## 4. Testing data recovery {params[number=1.4;position=prefix;anchor=backup-recovery-test]}

Backups are useless if they cannot be restored. Once a quarter, test the [recovery](../../instructions/restore-from-backup#backup-restore) of critical data. Check the recovery of non-critical data as needed — in cases where you have doubts about the success of a backup.

When restoring, verify:

- data completeness;
- that the recovery time meets your RTO;
- that services are operational after recovery.

## Comparison of recommendations for different data categories {params[number=1.5;position=prefix;anchor=backup-comparison]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Critical data</th>
<th class="tableblock halign-left valign-top"> Non-critical data</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Copy type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Both full and incremental are mandatory</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Full copies are mandatory, incremental — as needed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retention strategy</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GFS (4/12/5)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Limit on full copies: from 3 full copies at a time</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PITR</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Enabled for PostgreSQL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Testing frequency</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Every 3 months</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> As needed</p></td>
</tr>
</tbody>
</table>

By configuring backups according to these rules, you will get reliable data protection without overpaying. All settings can be [changed](../../instructions/manage-backup-plan#backup-plan-edit) at any time in the VK Cloud dashboard.

## How to reduce service usage costs {params[number=1.6;position=prefix;anchor=backup-cost-manage]}

- Keep track of the relevance of [manual](../../instructions/create-backup-copy#backup-copy-create) backups and delete unnecessary ones.
- When [configuring](../../instructions/create-backup-plan#backup-plan-create) a backup plan, reduce the number of days on which it runs.
- Use incremental copies for [non-critical](#backup-noncritical-data) data.
- Choose the right retention strategy:

  - Use a [limitation on the number of backups](../forward-incremental#backup-forward-incremental) if you only need the latest backups.
  - Use [GFS](../gfs-backup#backup-gfs) if you need backups from the beginning of a month or year. Enable only the levels you need and set the shortest retention periods that work for you.

  For a comparison of retention strategies, refer to [Service architecture](../architecture#backup-architecture-strategies-comparison).

- Use [deletion protection](/en/storage/backups/concepts/blocked-backup#backup-blocked) only when necessary. The longer deletion protection is active, the longer the copy retention period and the larger the data volume, which increases storage costs.