# Создание плана резервного копирования инстанса БД {params[number=1;position=prefix;anchor=terraform-backup-plan-db]}

План резервного копирования инстанса БД описывает ресурс [vkcs_backup_plan](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/backup_plan.md) с `provider_name = "dbaas"`.

Полное описание параметров — в [документации провайдера Terraform](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-backup-plan-db-prepare]}

1. [Установите и настройте](../../../quick-start#terraform-quick-start) Terraform. Если это было сделано ранее, убедитесь, что используется последняя версия Terraform и провайдера [terraform-provider-vkcs](https://github.com/vk-cs/terraform-provider-vkcs).
1. Узнайте идентификатор инстанса БД:

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
   1. В списке инстансов нажмите на имя нужного инстанса БД.
   1. На вкладке **Информация** найдите в таблице строку **ID СУБД**.

   Это идентификатор инстанса, а не название отдельной базы данных внутри СУБД.

## 1. Создайте конфигурацию Terraform {params[number=1.2;position=prefix;anchor=terraform-backup-plan-db-config]}






Для `provider_name = "dbaas"` в ресурсе `vkcs_backup_plan` задайте `incremental_backup = false`: инкрементальное копирование поддерживается только для ВМ.

1. Добавьте в файл `main.tf` ресурс [vkcs_backup_plan](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/backup_plan.md):

   ```hcl
   resource "vkcs_backup_plan" "database" {
     name               = "<НАЗВАНИЕ_ПЛАНА>"                # Название плана
     provider_name      = "dbaas"                           # Тип ресурса: инстанс БД
     incremental_backup = false                             # Только полные копии
     instance_ids       = ["<ID_ИНСТАНСА_БД>"]              # Инстанс БД

     schedule = {
       every_hours = <ПЕРИОДИЧНОСТЬ>                        # Интервал между запусками, часов
     }

     full_retention = {                                     # Стратегия хранения
       max_full_backup = <КОЛИЧЕСТВО_ПОЛНЫХ_КОПИЙ>          # Сколько полных копий хранить
     }
   }
   ```

   Здесь:

   - `<НАЗВАНИЕ_ПЛАНА>` — название плана резервного копирования.
   - `<ID_ИНСТАНСА_БД>` — идентификатор инстанса БД.
   - `<ПЕРИОДИЧНОСТЬ>` — интервал между запусками копирования в часах: `3`, `12` или `24`.
   - `<КОЛИЧЕСТВО_ПОЛНЫХ_КОПИЙ>` — сколько полных копий хранить.



## 2. Применение конфигурации {params[number=1.3;position=prefix;anchor=terraform-backup-plan-db-apply]}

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

1. [Убедитесь](../../../../../storage/backups/instructions/manage-backup-plan#backup-plan-view) в личном кабинете, что параметры плана соответствуют конфигурации, и дождитесь первого резервного копирования по расписанию. Успешное выполнение `apply` не означает, что первая копия уже создана.

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=terraform-backup-plan-db-delete]}

Некоторые объекты, созданные в этом сценарии, например план резервного копирования, потребляют ресурсы. Если они вам больше не нужны, удалите их:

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
