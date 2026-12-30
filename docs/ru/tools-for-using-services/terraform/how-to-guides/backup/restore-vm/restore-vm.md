# Восстановление ВМ из резервной копии {params[number=1;position=prefix;anchor=terraform-backup-restore-vm]}

Восстановление запускается при создании ресурса [vkcs_compute_instance](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/compute_instance.md) с параметром `checkpoint_id`. В результате создается новая ВМ, исходная ВМ не заменяется.

Для инстансов БД восстановление через `checkpoint_id` не поддерживается: используйте инструкцию [Восстановление инстанса БД из резервной копии](../restore-db#terraform-backup-restore-db).

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-backup-restore-vm-prepare]}

1. [Установите и настройте](../../../quick-start#terraform-quick-start) Terraform с версией провайдера [terraform-provider-vkcs](https://github.com/vk-cs/terraform-provider-vkcs) 0.20.0 или новее.
1. [Проверьте](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas) квоты проекта и убедитесь, что на балансе достаточно средств.
1. [Получите](../view-backups#terraform-backup-view) список копий плана и запишите `checkpoint_id` нужной копии.
1. [Узнайте](/ru/networks/vnet/instructions/net#vnet-net-view) идентификатор сети, в которой будет создана новая ВМ.
1. [Узнайте](/ru/tools-for-using-services/vk-cloud-account/instructions/account-manage/keypairs#vk-cloud-account-manage-keypairs-view) название ключевой пары, которая будет использоваться для новой ВМ.

## 1. Создайте конфигурацию Terraform {params[number=1.2;position=prefix;anchor=terraform-backup-restore-vm-config]}

Диски, шаблон конфигурации и группы безопасности берутся из резервной копии. Если указан `checkpoint_id`, нельзя использовать параметры `image`, `block_device`, `user_data`, `config_drive`, `personality`, `scheduler_hints`, `network_mode`, `metadata`, `cloud_monitoring`, `network.port` и `network.fixed_ip_v4`, а также настройки флейвора и групп безопасности. Точный список несовместимых параметров смотрите в документации провайдера.

Источник данных `vkcs_backup_restore` в конфигурации ниже позволяет прочитать статус и причины ошибок операции восстановления. Идентификатор операции доступен в атрибуте `restore_id` восстановленной ВМ. Если проверка статуса не нужна, удалите из конфигурации блоки `output` и `data`.

1. Добавьте в файл `main.tf` ресурс [vkcs_compute_instance](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/compute_instance.md) с параметром `checkpoint_id`:

   ```hcl
   resource "vkcs_compute_instance" "restored" {
     name               = "<ИМЯ_ВМ>"                        # Имя новой ВМ
     checkpoint_id      = "<ID_ТОЧКИ_ВОССТАНОВЛЕНИЯ>"                      # Копия, из которой восстанавливается ВМ
     source_resource_id = "<ID_ИСХОДНОЙ_ВМ>"                # Опционально: какая ВМ из копии восстанавливается
     key_pair           = "<ИМЯ_КЛЮЧЕВОЙ_ПАРЫ>"             # Ключевая пара
     availability_zone  = "<ЗОНА_ДОСТУПНОСТИ>"              # Опционально: зона доступности

     network {
       uuid = "<ID_СЕТИ>"                                   # Сеть новой ВМ
     }
   }

   # Опционально: идентификаторы новой ВМ и операции восстановления, проверка статуса
   output "restored_vm_id" {
     value = vkcs_compute_instance.restored.id              # Идентификатор новой ВМ
   }

   output "restore_operation_id" {
     value = vkcs_compute_instance.restored.restore_id      # Идентификатор операции восстановления
   }

   data "vkcs_backup_restore" "status" {
     restore_id = vkcs_compute_instance.restored.restore_id # Операция восстановления
   }

   output "restore_status" {
     value = data.vkcs_backup_restore.status.resources_status
   }

   output "restore_reasons" {
     value = data.vkcs_backup_restore.status.resources_reason
   }
   ```

   Здесь:

   - `<ИМЯ_ВМ>` — имя новой ВМ.
   - `<ID_ТОЧКИ_ВОССТАНОВЛЕНИЯ>` — идентификатор точки восстановления (`checkpoint_id`), из которой восстанавливается ВМ. Возьмите значение `checkpoint_id` из `backup_resources` в выводе [просмотра копий плана](../view-backups#terraform-backup-view).
   - (опционально) `<ID_ИСХОДНОЙ_ВМ>` — идентификатор исходной ВМ. Если в точке восстановления несколько ВМ, укажите нужную ВМ. Если ВМ одна, параметр можно не задавать.
   - `<ИМЯ_КЛЮЧЕВОЙ_ПАРЫ>` — название ключевой пары.
   - (опционально) `<ЗОНА_ДОСТУПНОСТИ>` — зона доступности. Если параметр задан, он переопределяет зону из копии.
   - `<ID_СЕТИ>` — идентификатор сети для новой ВМ.

## 2. Применение конфигурации {params[number=1.3;position=prefix;anchor=terraform-backup-restore-vm-apply]}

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

1. Проверьте, что новая ВМ доступна, и сверьте данные приложения с выбранной точкой восстановления. Статуса операции для этого недостаточно.

<warn>


Восстановленная ВМ управляется Terraform как обычный ресурс `vkcs_compute_instance`. Если вы удалите ресурс из конфигурации или выполните `terraform destroy`, восстановленная ВМ будет удалена.

</warn>

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=terraform-backup-restore-vm-delete]}

Некоторые объекты, созданные в этом сценарии, например новая ВМ, потребляют ресурсы. Если они вам больше не нужны, удалите их:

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
