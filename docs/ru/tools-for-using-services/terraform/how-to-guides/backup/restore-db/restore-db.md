# Восстановление инстанса БД из резервной копии {params[number=1;position=prefix;anchor=terraform-backup-restore-db]}

Чтобы создать инстанс БД из резервной копии, добавьте в ресурс [vkcs_db_instance](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/db_instance.md) блок `restore_point`. В результате создается новый инстанс, исходный инстанс не заменяется.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-backup-restore-db-prepare]}

1. [Установите и настройте](../../../quick-start#terraform-quick-start) Terraform. Если это было сделано ранее, убедитесь, что используется последняя версия Terraform и провайдера [terraform-provider-vkcs](https://github.com/vk-cs/terraform-provider-vkcs).
1. [Проверьте](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas) квоты проекта и убедитесь, что на балансе достаточно средств.
1. [Создайте](../../dbaas/create-db-instance#terraform-create-db-instance) конфигурацию Terraform для нового инстанса БД. В эту конфигурацию вы добавите блок `restore_point`.
1. [Узнайте](/ru/storage/backups/instructions/manage-backup-copy#backup-copy-view-list) идентификатор резервной копии, из которой восстанавливается инстанс.

## 1. Создайте конфигурацию Terraform {params[number=1.2;position=prefix;anchor=terraform-backup-restore-db-config]}

В примере показан только блок `restore_point` для ресурса `vkcs_db_instance`, а не вся конфигурация Terraform.

1. Добавьте в файл `main.tf` ресурс [vkcs_db_instance](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/db_instance.md) с блоком `restore_point`:

   ```hcl
   resource "vkcs_db_instance" "restored" {
     ...                                                    # Параметры нового инстанса БД

     restore_point {
       backup_id = "<ID_КОПИИ>"                             # Копия, из которой восстанавливается инстанс
       target    = "<ДАТА_И_ВРЕМЯ>"                         # Опционально: момент времени для восстановления
     }
   }
   ```

   Здесь:

   - `<ID_КОПИИ>` — идентификатор резервной копии.
   - (Опционально) `<ДАТА_И_ВРЕМЯ>` — момент времени, на который восстанавливается инстанс: дата и время в формате `2021-10-06 01:02:00` или значение `latest` (последний доступный момент). Параметр `target` используется только при восстановлении из копий PITR для PostgreSQL.

## 2. Применение конфигурации {params[number=1.3;position=prefix;anchor=terraform-backup-restore-db-apply]}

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

1. Убедитесь, что новый инстанс доступен, и сверьте данные с выбранной копией. При восстановлении из копии PITR сверьте данные с указанным моментом времени.

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=terraform-backup-restore-db-delete]}

Некоторые объекты, созданные в этом сценарии, например новый инстанс БД, потребляют ресурсы. Если они вам больше не нужны, удалите их:

1. Удалите из конфигурации блок ресурса и ссылки на него.
1. Просмотрите план изменений. Убедитесь, что запланировано удаление только этого ресурса:

   ```console
   terraform plan
   ```

1. Примените изменения. Для подтверждения введите `yes`:

   ```console
   terraform apply
   ```

1. Дождитесь завершения операции.
