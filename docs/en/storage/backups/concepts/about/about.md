# About the service {params[number=1;position=prefix;anchor=backup-about]}

Cloud Backup lets you create backups of cloud resources and restore the resources from these backups. You can back up:

- virtual machines (VMs)
- analytical database instances
- database instances

You can create backups:

- [manually](../../instructions/create-backup-copy#backup-copy-create), for example, before operations that risk data loss
- [automatically](../../instructions/create-backup-plan#backup-plan-create) on a pre-configured schedule

  For scheduled backups, you can choose one of the storage strategies: a [limit on the number of full copies](../forward-incremental#backup-forward-incremental) or [GFS](../gfs-backup#backup-gfs) (Grandfather-Father-Son).

For details on how manual and automatic backups differ and how retention strategies compare, refer to [Service architecture](../architecture#backup-architecture-manual-auto).

To protect VM backups from deletion, set up a [lock](../blocked-backup#backup-blocked). You can't use a deletion lock with the GFS strategy.

For PostgreSQL, Cloud Backup also supports continuous archiving and point-in-time recovery ([Point-in-Time Recovery, PITR](../../instructions/point-in-time-recovery-pitr#backup-pitr)).

To automate some operations, you can use Terraform. For details, refer to the [Terraform provider documentation](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/backup_plan.md).

## What's next {params[number=1.1;position=prefix;anchor=backup-about-next-steps]}

- Learn about the [service architecture](../architecture#backup-architecture).
- [Create a backup manually](../../instructions/create-backup-copy#backup-copy-create).
- [Create a backup plan](../../instructions/create-backup-plan#backup-plan-create).
- Read the [recommendations for configuring backups](../best-practices#backup-best-practices).
- Learn about the service [quotas and limits](../quotasandlimits#backup-concepts-quotasandlimits).
- Learn [how the service is billed](../../tariffication#backup-backup-cost).
