# Настройка расписания PITR для инстанса PostgreSQL {params[number=1;position=prefix;anchor=terraform-backup-pitr]}

Расписание [PITR](/ru/storage/backups/instructions/point-in-time-recovery-pitr#backup-pitr) описывает блок `backup_schedule` в ресурсе [vkcs_db_instance](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/db_instance.md). Блок доступен только для СУБД PostgreSQL.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-backup-pitr-prepare]}

1. [Установите и настройте](../../../quick-start#terraform-quick-start) Terraform. Если это было сделано ранее, убедитесь, что используется последняя версия Terraform и провайдера [terraform-provider-vkcs](https://github.com/vk-cs/terraform-provider-vkcs).
1. [Создайте](../../dbaas/create-db-instance#terraform-create-db-instance) конфигурацию Terraform для инстанса БД с СУБД PostgreSQL. В эту конфигурацию вы добавите блок `backup_schedule`.

## Настройка расписания {params[number=1.2;position=prefix;anchor=terraform-backup-pitr-create]}

1. Добавьте блок `backup_schedule` в ресурс `vkcs_db_instance` для PostgreSQL:

   ```hcl
   resource "vkcs_db_instance" "postgres" {
     ...

     backup_schedule {
       name           = "<НАЗВАНИЕ_РАСПИСАНИЯ>"
       start_hours    = <ЧАС_НАЧАЛА>
       start_minutes  = <МИНУТЫ_НАЧАЛА>
       interval_hours = <ИНТЕРВАЛ>
       keep_count     = <КОЛИЧЕСТВО_КОПИЙ>
     }
   }
   ```

   Здесь:

   - `<НАЗВАНИЕ_РАСПИСАНИЯ>` — название расписания PITR.
   - `<ЧАС_НАЧАЛА>` — час первого запуска копирования.
   - `<МИНУТЫ_НАЧАЛА>` — минуты первого запуска копирования.
   - `<ИНТЕРВАЛ>` — интервал между запусками копирования в часах: `3`, `6`, `8`, `12` или `24`.
   - `<КОЛИЧЕСТВО_КОПИЙ>` — сколько копий хранить.

   Все параметры блока `backup_schedule` обязательны.

1. Инициализируйте Terraform. Команда подготовит рабочую директорию и загрузит провайдер:

   ```console
   terraform init
   ```

1. Проверьте корректность конфигурации:

   ```console
   terraform validate
   ```

1. Просмотрите план изменений. Убедитесь, что будут созданы, изменены или удалены только нужные ресурсы:

   ```console
   terraform plan
   ```

1. Примените конфигурацию. Для подтверждения введите `yes`:

   ```console
   terraform apply
   ```

## Что дальше {params[number=1.3;position=prefix;anchor=terraform-backup-pitr-next]}

[Восстановление инстанса БД из резервной копии](../restore-db#terraform-backup-restore-db).
