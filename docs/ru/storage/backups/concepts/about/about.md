# О сервисе {params[number=1;position=prefix;anchor=backup-about]}
Cloud Backup позволяет создавать резервные копии облачных ресурсов и восстанавливать их из созданных копий. Резервное копирование поддерживается для:

- виртуальных машин (ВМ);
  
- инстансов аналитических баз данных;
  
- инстансов баз данных.
  


Резервные копии можно создавать:

- [вручную](../../instructions/create-backup-copy#backup-copy-create), например, перед операциями, связанными с риском утраты данных;
- [автоматически](../../instructions/create-backup-plan#backup-plan-create) по заранее настроенному расписанию. 

   Для копирования по расписанию доступны стратегии хранения: [ограничение числа полных копий](../forward-incremental#backup-forward-incremental) или [GFS](../gfs-backup#backup-gfs) (Grandfather-Father-Son, «дед-отец-сын»).

Подробнее об отличиях ручных и автоматических копий и о сравнении стратегий хранения в разделе [Архитектура сервиса](../architecture#backup-architecture-manual-auto).

Чтобы защитить резервные копии ВМ от удаления, настройте [блокировку](../blocked-backup#backup-blocked). Блокировка от удаления несовместима со стратегией хранения GFS.

Для СУБД PostgreSQL также поддерживается механизм непрерывного архивирования и восстановления на момент времени ([Point-in-Time Recovery, PITR](../../instructions/point-in-time-recovery-pitr#backup-pitr)).

Для автоматизации части операций можно использовать Terraform. Подробнее в [документации Terraform-провайдера](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/backup_plan.md).

## Что дальше {params[number=1.1;position=prefix;anchor=backup-about-next-steps]}

- [Познакомьтесь с архитектурой сервиса](../architecture#backup-architecture).
- [Создайте резервную копию вручную](../../instructions/create-backup-copy#backup-copy-create).
- [Создайте план резервного копирования](../../instructions/create-backup-plan#backup-plan-create).
- [Изучите рекомендации по настройке резервного копирования](../best-practices#backup-best-practices).
- [Узнайте о квотах и лимитах сервиса](../quotasandlimits#backup-concepts-quotasandlimits).
- [Узнайте, как тарифицируется сервис](../../tariffication#backup-backup-cost).
  
