# Создание плана резервного копирования ВМ {params[number=1;position=prefix;anchor=terraform-backup-plan-vm]}

С помощью Terraform-провайдера [terraform-provider-vkcs](https://github.com/vk-cs/terraform-provider-vkcs/tree/master) вы можете создавать планы резервного копирования виртуальных машин. В статье приведены готовые варианты конфигурации, затрагивающие разные сценарии резервного копирования.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-backup-plan-vm-prepare]}

1. [Установите и настройте](../../../quick-start#terraform-quick-start) Terraform с версией провайдера [terraform-provider-vkcs](https://github.com/vk-cs/terraform-provider-vkcs) 0.20.0 или новее.
1. [Узнайте](/ru/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-info-get) идентификатор ВМ и идентификаторы ее дисков, для которых создается план. Если нужно копировать все диски ВМ, идентификаторы дисков узнавать не обязательно.

## 1. Создайте конфигурацию Terraform {params[number=1.2;position=prefix;anchor=terraform-backup-plan-vm-config]}

Настройте конфигурацию для создания плана резервного копирования ВМ через Terraform, используя один из готовых вариантов:

- [Полное резервное копирование всех дисков ВМ по дням недели и с ограничением по количеству копий](#terraform-backup-plan-vm-config-weekdays).
- [Полное резервное копирование отдельных дисков ВМ с заданной периодичностью и ограничением на хранение по стратегии GFS](#terraform-backup-plan-vm-config-gfs).
- [Полное и инкрементальное резервное копирование всех дисков ВМ с ограничением по количеству копий](#terraform-backup-plan-vm-config-incremental).

Примеры можно изменять, но не все параметры совместимы между собой:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 28.5714%;">
<col style="width: 42.8572%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Несовместим с</th>
<th class="tableblock halign-left valign-top"> Пояснение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `instance_ids`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `backup_targets`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Задайте либо `instance_ids` для копирования всех дисков ВМ, либо `backup_targets` для выбора отдельных дисков</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `full_retention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gfs_retention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Задайте ровно одну стратегию хранения: для `full_retention` обязателен параметр `max_full_backup`, для `gfs_retention` — `gfs_weekly`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `schedule.every_hours`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `schedule.date`, `schedule.time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Задайте либо периодичность, либо дни недели и время запуска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `incremental_backup = true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Несколько дней в `schedule.date`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> При создании полных и инкрементальных копий укажите один день недели для полной копии</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `object_lock`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gfs_retention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Блокировку нельзя использовать вместе со стратегией хранения GFS</p></td>
</tr>
</tbody>
</table>

### Полное резервное копирование всех дисков ВМ по дням недели и с ограничением по количеству копий {params[number=1.2.1;position=prefix;anchor=terraform-backup-plan-vm-config-weekdays]}



1. Добавьте в файл `main.tf` ресурс [vkcs_backup_plan](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/backup_plan.md):

   ```hcl
   resource "vkcs_backup_plan" "vm" {
     name               = "<НАЗВАНИЕ_ПЛАНА>"                # Название плана
     provider_name      = "cloud_servers"                   # Тип ресурса: ВМ
     incremental_backup = false                             # Только полные копии
     instance_ids       = ["<ID_ВМ>"]                       # Все диски ВМ

     schedule = {
       date = <ДНИ_НЕДЕЛИ>                                  # Дни создания копий
       time = "<ВРЕМЯ_ЗАПУСКА>"                             # Время запуска копирования
     }

     full_retention = {                                     # Стратегия хранения
       max_full_backup = <КОЛИЧЕСТВО_ПОЛНЫХ_КОПИЙ>          # Сколько полных копий хранить
     }
   }
   ```

   Здесь:

   - `<НАЗВАНИЕ_ПЛАНА>` — название плана резервного копирования.
   - `<ID_ВМ>` — идентификатор ВМ, для которой создается план.
   - `<ДНИ_НЕДЕЛИ>` — список дней недели, в которые создаются копии, например `["Mo", "We", "Fr"]`. Допустимые значения:

     - `Mo` — понедельник;
     - `Tu` — вторник;
     - `We` — среда;
     - `Th` — четверг;
     - `Fr` — пятница;
     - `Sa` — суббота;
     - `Su` — воскресенье.

   - `<ВРЕМЯ_ЗАПУСКА>` — время запуска копирования в формате `чч:мм+часовой пояс`, например `04:00+03`. Если часовой пояс не указан, используется UTC.
   - `<КОЛИЧЕСТВО_ПОЛНЫХ_КОПИЙ>` — сколько полных копий хранить.






### Полное резервное копирование отдельных дисков ВМ с заданной периодичностью и ограничением на хранение по стратегии GFS {params[number=1.2.2;position=prefix;anchor=terraform-backup-plan-vm-config-gfs]}




1. Добавьте в файл `main.tf` ресурс [vkcs_backup_plan](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/backup_plan.md):

   ```hcl
   resource "vkcs_backup_plan" "vm" {
     name               = "<НАЗВАНИЕ_ПЛАНА>"                # Название плана
     provider_name      = "cloud_servers"                   # Тип ресурса: ВМ
     incremental_backup = false                             # Только полные копии

     backup_targets = [{
       instance_id = "<ID_ВМ>"                              # ВМ
       volume_ids  = ["<ID_ДИСКА>"]                         # Опционально: диски ВМ. Если не задан, копируются все диски
     }]

     schedule = {
       every_hours = <ПЕРИОДИЧНОСТЬ>                        # Интервал между запусками, часов
     }

     gfs_retention = {                                      # Стратегия хранения GFS
       gfs_weekly  = <КОЛИЧЕСТВО_НЕДЕЛЬ>                    # Сколько недель хранить недельные копии
       gfs_monthly = <КОЛИЧЕСТВО_МЕСЯЦЕВ>                   # Опционально: сколько месяцев хранить месячные копии
       gfs_yearly  = <КОЛИЧЕСТВО_ЛЕТ>                       # Опционально: сколько лет хранить годовые копии
     }
   }
   ```

   Здесь:

   - `<НАЗВАНИЕ_ПЛАНА>` — название плана резервного копирования.
   - `<ID_ВМ>` — идентификатор ВМ, для которой создается план.
   - (Опционально) `<ID_ДИСКА>` — идентификатор диска ВМ. Каждый элемент `backup_targets` описывает одну ВМ и ее диски.
   - `<ПЕРИОДИЧНОСТЬ>` — интервал между запусками копирования в часах: `3`, `12` или `24`.
   - `<КОЛИЧЕСТВО_НЕДЕЛЬ>` — сколько недель хранить недельные полные копии.
   - (Опционально) `<КОЛИЧЕСТВО_МЕСЯЦЕВ>` — сколько месяцев хранить ежемесячные полные копии.
   - (Опционально) `<КОЛИЧЕСТВО_ЛЕТ>` — сколько лет хранить годовые полные копии.





### Полное и инкрементальное резервное копирование всех дисков ВМ с ограничением по количеству копий {params[number=1.2.3;position=prefix;anchor=terraform-backup-plan-vm-config-incremental]}




1. Добавьте в файл `main.tf` ресурс [vkcs_backup_plan](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/backup_plan.md):

   ```hcl
   resource "vkcs_backup_plan" "vm" {
     name               = "<НАЗВАНИЕ_ПЛАНА>"                # Название плана
     provider_name      = "cloud_servers"                   # Тип ресурса: ВМ
     incremental_backup = false                             # Только полные копии

     backup_targets = [{
       instance_id = "<ID_ВМ>"                              # ВМ
       volume_ids  = ["<ID_ДИСКА>"]                         # Опционально: диски ВМ. Если не задан, копируются все диски
     }]

     schedule = {
       every_hours = <ПЕРИОДИЧНОСТЬ>                        # Интервал между запусками, часов
     }

     gfs_retention = {                                      # Стратегия хранения GFS
       gfs_weekly  = <КОЛИЧЕСТВО_НЕДЕЛЬ>                    # Сколько недель хранить недельные копии
       gfs_monthly = <КОЛИЧЕСТВО_МЕСЯЦЕВ>                   # Опционально: сколько месяцев хранить месячные копии
       gfs_yearly  = <КОЛИЧЕСТВО_ЛЕТ>                       # Опционально: сколько лет хранить годовые копии
     }
   }
   ```

   Здесь:

   - `<НАЗВАНИЕ_ПЛАНА>` — название плана резервного копирования.
   - `<ID_ВМ>` — идентификатор ВМ, для которой создается план.
   - (Опционально) `<ID_ДИСКА>` — идентификатор диска ВМ. Каждый элемент `backup_targets` описывает одну ВМ и ее диски.
   - `<ПЕРИОДИЧНОСТЬ>` — интервал между запусками копирования в часах: `3`, `12` или `24`.
   - `<КОЛИЧЕСТВО_НЕДЕЛЬ>` — сколько недель хранить недельные полные копии.
   - (Опционально) `<КОЛИЧЕСТВО_МЕСЯЦЕВ>` — сколько месяцев хранить ежемесячные полные копии.
   - (Опционально) `<КОЛИЧЕСТВО_ЛЕТ>` — сколько лет хранить годовые полные копии.





В этом варианте в указанный день недели создается полная копия, в остальные дни в то же время — [инкрементальные копии](/ru/storage/backups/concepts/forward-incremental#backup-forward-incremental).





1. Добавьте в файл `main.tf` ресурс [vkcs_backup_plan](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/backup_plan.md):

   ```hcl
   resource "vkcs_backup_plan" "vm" {
     name               = "<НАЗВАНИЕ_ПЛАНА>"                # Название плана
     provider_name      = "cloud_servers"                   # Тип ресурса: ВМ
     incremental_backup = true                              # Полные и инкрементальные копии
     instance_ids       = ["<ID_ВМ>"]                       # Все диски ВМ

     schedule = {
       date = ["<ДЕНЬ_ПОЛНОЙ_КОПИИ>"]                       # День создания полной копии
       time = "<ВРЕМЯ_ЗАПУСКА>"                             # Время запуска копирования
     }

     full_retention = {                                     # Стратегия хранения
       max_full_backup = <КОЛИЧЕСТВО_ПОЛНЫХ_КОПИЙ>          # Сколько полных копий хранить
     }
   }
   ```

   Здесь:

   - `<НАЗВАНИЕ_ПЛАНА>` — название плана резервного копирования.
   - `<ID_ВМ>` — идентификатор ВМ, для которой создается план.
   - `<ДЕНЬ_ПОЛНОЙ_КОПИИ>` — день недели, в который создается полная копия: `Mo`, `Tu`, `We`, `Th`, `Fr`, `Sa` или `Su`.
   - `<ВРЕМЯ_ЗАПУСКА>` — время запуска копирования в формате `чч:мм+часовой пояс`, например `04:00+03`. Если часовой пояс не указан, используется UTC.
   - `<КОЛИЧЕСТВО_ПОЛНЫХ_КОПИЙ>` — сколько полных копий хранить. Инкрементальные копии в это количество не входят.




## 2. (Опционально) Настройка защиты резервных копий от удаления {params[number=1.3;position=prefix;anchor=terraform-backup-plan-vm-protect]}

Чтобы включить [защиту резервных копий от удаления](/ru/storage/backups/concepts/blocked-backup#backup-blocked), добавьте в ресурс плана блок `object_lock`. Защита применяется только к копиям, которые создаются после применения конфигурации.

Типы блокировки:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Тип (`type`)</th>
<th class="tableblock halign-left valign-top"> Описание</th>
<th class="tableblock halign-left valign-top"> Срок защиты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `compliance`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Строгая временная блокировка</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Задайте параметр `days` — срок защиты в днях от 1 до 1095</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `governance`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Временная блокировка, которую можно продлить или снять через личный кабинет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Задайте параметр `days` — срок защиты в днях от 1 до 1095</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `legalhold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бессрочная блокировка</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметр `days` не задается, укажите только `type`</p></td>
</tr>
</tbody>
</table>

Блокировку нельзя использовать вместе со стратегией хранения GFS (`gfs_retention`), поэтому для плана с защитой от удаления используйте `full_retention`.

Выберите один из вариантов защиты:

- [Временная блокировка на заданное количество дней](#terraform-backup-plan-vm-protect-days)
- [Бессрочная блокировка](#terraform-backup-plan-vm-protect-legalhold)

### Временная блокировка на заданное количество дней {params[number=1.3.1;position=prefix;anchor=terraform-backup-plan-vm-protect-days]}







Добавьте в ресурс `vkcs_backup_plan`, созданный на предыдущем шаге, блок `object_lock`:

   ```hcl
   object_lock = {                                          # Защита копий от удаления
     type = "<РЕЖИМ_БЛОКИРОВКИ>"                            # compliance или governance
     days = <КОЛИЧЕСТВО_ДНЕЙ>                               # Срок защиты, дней
   }
   ```

   Здесь:

   - `<РЕЖИМ_БЛОКИРОВКИ>` — режим временной блокировки: `compliance` или `governance`.
   - `<КОЛИЧЕСТВО_ДНЕЙ>` — срок защиты копий в днях, от 1 до 1095.


### Бессрочная блокировка {params[number=1.3.2;position=prefix;anchor=terraform-backup-plan-vm-protect-legalhold]}








Добавьте в ресурс `vkcs_backup_plan`, созданный на предыдущем шаге, блок `object_lock`:

   ```hcl
   object_lock = {                                          # Защита копий от удаления
     type = "legalhold"                                     # Бессрочная блокировка
   }
   ```

<warn>


Изменение или удаление блока `object_lock` не снимает защиту с ранее созданных копий. Новые параметры защиты применяются только к копиям, созданным после применения конфигурации. Если для существующего плана защита включена, а в конфигурации `object_lock` не указан, при следующем применении защита для новых копий будет отключена.

</warn>

Отдельной операции снятия блокировки (Legal Hold) с существующей копии Terraform не предоставляет. Управлять блокировкой копий можно в [личном кабинете](/ru/storage/backups/instructions/manage-backup-copy#backup-copy-manage).

## 3. Применение конфигурации {params[number=1.4;position=prefix;anchor=terraform-backup-plan-vm-apply]}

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

## Удалите неиспользуемые ресурсы {params[number=1.5;position=prefix;anchor=terraform-backup-plan-vm-delete]}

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

## Что дальше {params[number=1.6;position=prefix;anchor=terraform-backup-plan-vm-next]}

- [Просмотр резервных копий плана](../view-backups#terraform-backup-view).
- [Восстановление ВМ из резервной копии](../restore-vm#terraform-backup-restore-vm).
