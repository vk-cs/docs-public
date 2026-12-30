# Просмотр резервных копий плана {params[number=1;position=prefix;anchor=terraform-backup-view]}

Источник данных `vkcs_backup_checkpoints` возвращает ресурсы плана резервного копирования и их резервные копии с полями `checkpoint_id`, `created_at`, `status` и `object_lock`. Получение этих данных не создает копию и не меняет ее защиту.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-backup-view-prepare]}

1. [Установите и настройте](../../../quick-start#terraform-quick-start) Terraform с версией провайдера [terraform-provider-vkcs](https://github.com/vk-cs/terraform-provider-vkcs) 0.20.0 или новее.
1. [Узнайте](/ru/storage/backups/how-to-guides/api-examples#backup-api-examples-get-plan) идентификатор плана резервного копирования: выполните запрос `GET /v1/{project_id}/plans` и скопируйте `id` нужного плана из массива `plans`.

## Получение списка копий {params[number=1.2;position=prefix;anchor=terraform-backup-view-get]}

1. Добавьте в файл `main.tf` источник данных и вывод:

   ```hcl
   data "vkcs_backup_checkpoints" "plan" {
     plan_id = "<ID_ПЛАНА>"
   }

   output "backup_resources" {
     value = data.vkcs_backup_checkpoints.plan.resources
   }
   ```

   Здесь `<ID_ПЛАНА>` — идентификатор плана резервного копирования.

1. Инициализируйте Terraform. Команда подготовит рабочую директорию и загрузит провайдер:

   ```console
   terraform init
   ```

1. Примените конфигурацию. Для подтверждения введите `yes`:

   ```console
   terraform apply
   ```

1. Найдите нужную копию в выводе `backup_resources` и сохраните ее `checkpoint_id`. Он понадобится для [восстановления ВМ](../restore-vm#terraform-backup-restore-vm).

   Чтобы выбрать нужную копию, ориентируйтесь на время создания, статус и ВМ, которой принадлежит копия. Не путайте `checkpoint_id` с идентификатором копии отдельного диска. Не полагайтесь на порядок элементов в списке: последний элемент не обязательно соответствует последней успешной копии.
