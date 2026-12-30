# Создание ручной резервной копии инстанса БД {params[number=1;position=prefix;anchor=terraform-backup-manual-db]}

Ручную резервную копию инстанса БД создает ресурс [vkcs_db_backup](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/db_backup.md). Ресурс помечен как устаревший, но его по-прежнему можно использовать для создания разовой копии. Копия создается один раз при применении конфигурации, расписание для нее не задается.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-backup-manual-db-prepare]}

1. [Установите и настройте](../../../quick-start#terraform-quick-start) Terraform. Если это было сделано ранее, убедитесь, что используется последняя версия Terraform и провайдера [terraform-provider-vkcs](https://github.com/vk-cs/terraform-provider-vkcs).
1. Узнайте идентификатор инстанса или кластера БД:

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
   1. В списке инстансов нажмите на имя нужного инстанса БД.
   1. На вкладке **Информация** найдите в таблице строку **ID СУБД**.

## 1. Создайте конфигурацию Terraform {params[number=1.2;position=prefix;anchor=terraform-backup-manual-db-config]}

1. Добавьте в файл `main.tf` ресурс [vkcs_db_backup](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/db_backup.md):

   ```hcl
   resource "vkcs_db_backup" "backup" {
     name             = "<НАЗВАНИЕ_КОПИИ>"                  # Название копии
     dbms_id          = "<ID_ИНСТАНСА_БД>"                  # Инстанс или кластер БД
     description      = "<ОПИСАНИЕ_КОПИИ>"                  # Опционально: описание копии
     container_prefix = "<ПРЕФИКС_КОНТЕЙНЕРА>"              # Опционально: префикс контейнера
     region           = "<РЕГИОН>"                          # Опционально: регион
   }
   ```

   Здесь:

   - `<НАЗВАНИЕ_КОПИИ>` — название резервной копии.
   - `<ID_ИНСТАНСА_БД>` — идентификатор инстанса или кластера БД.
   - (Опционально) `<ОПИСАНИЕ_КОПИИ>` — описание резервной копии.
   - (Опционально) `<ПРЕФИКС_КОНТЕЙНЕРА>` — префикс названия контейнера объектного хранилища, в котором сохраняется копия.
   - (Опционально) `<РЕГИОН>` — регион, в котором создается копия. Если не указан, используется регион провайдера.

## 2. Применение конфигурации {params[number=1.3;position=prefix;anchor=terraform-backup-manual-db-apply]}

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

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=terraform-backup-manual-db-delete]}

Некоторые объекты, созданные в этом сценарии, например резервная копия инстанса БД, потребляют ресурсы. Если они вам больше не нужны, удалите их:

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

## Что дальше {params[number=1.5;position=prefix;anchor=terraform-backup-manual-db-next]}

[Восстановление инстанса БД из резервной копии](../restore-db#terraform-backup-restore-db).
