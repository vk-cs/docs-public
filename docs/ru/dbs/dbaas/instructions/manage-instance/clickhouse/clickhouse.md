# ClickHouse {params[number=1;position=prefix;anchor=dbaas-clickhouse]}

## Запуск, перезапуск и остановка инстанса БД {params[number=1.1;position=prefix;anchor=dbaas-clickhouse-start-restart]}

<info>


Инстанс БД в конфигурации **Кластер** нельзя запустить, перезапустить или остановить.

</info>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Выполните нужную операцию:

   <tabs>
   <tablist>
   <tab>Запустить инстанс</tab>
   <tab>Перезапустить инстанс</tab>
   <tab>Остановить инстанс</tab>
   </tablist>
   <tabpanel>
   
   
      
   Выполните одно из действий:

   - Выберите с помощью флажков один или несколько инстансов БД, затем нажмите кнопку **Запустить**.
   - Нажмите ![](../../../../../assets/more-icon.svg "inline") для хоста инстанса БД и выберите пункт **Запустить**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Выполните одно из действий:

   - Выберите с помощью флажков один или несколько инстансов БД, затем нажмите кнопку **Перезапустить**.
   - Нажмите ![](../../../../../assets/more-icon.svg "inline") для хоста инстанса БД и выберите пункт **Перезапустить**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Выполните одно из действий:

   - Выберите с помощью флажков один или несколько инстансов БД, затем нажмите кнопку **Остановить**.
   - Нажмите ![](../../../../../assets/more-icon.svg "inline") для хоста инстанса БД и выберите пункт **Остановить**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Получение информации об инстансе БД и его хостах {params[number=1.2;position=prefix;anchor=dbaas-clickhouse-get-info]}

Для активного и остановленного инстансов БД доступна разная информация.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Выполните нужную операцию:

   - Чтобы посмотреть информацию об инстансе БД, нажмите на его имя.

   - Чтобы посмотреть информацию об отдельном хосте инстанса БД, нажмите на имя хоста.

   Откроется страница с информацией.

</tabpanel>
</tabs>

## Управление внешним IP-адресом {params[number=1.3;position=prefix;anchor=dbaas-clickhouse-ip-management]}

Вы можете назначить внешний IP-адрес или отвязать его на уровне отдельного хоста, входящего в состав инстанса БД:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Выполните нужную операцию:

   <tabs>
   <tablist>
   <tab>Назначить внешний IP-адрес хосту</tab>
   <tab>Отвязать внешний IP-адрес от хоста</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного хоста.
   1. Выберите пункт **Назначить внешний IP**.
   1. Выберите существующий IP-адрес или пункт **Добавить новый IP** из выпадающего списка.
   1. Нажмите кнопку **Подтвердить**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного хоста.
   1. Выберите пункт **Отвязать внешний IP**.
   1. Нажмите кнопку **Подтвердить**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Создание резервной копии {params[number=1.4;position=prefix;anchor=dbaas-clickhouse-create-backup]}

Операция подробно описана в разделе [Создание резервной копии вручную](../../../../../storage/backups/instructions/create-backup-copy#backup-copy-create).

## Вертикальное масштабирование {params[number=1.5;position=prefix;anchor=dbaas-clickhouse-vertical-autoscaling]}

Вы можете изменять тип виртуальной машины, который используется хостом (в конфигурации **Single**) или шардом (в конфигурации **Кластер**):

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Чтобы выполнить вертикальное масштабирование:

   <tabs>
   <tablist>
   <tab>Конфигурация Single</tab>
   <tab>Конфигурация Кластер</tab>
   </tablist>
   <tabpanel>
   
   

   1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для хоста инстанса БД и выберите пункт **Вертикальное масштабирование**.
   1. Выберите нужную категорию и тип виртуальной машины.
   1. Нажмите кнопку **Сохранить размер**.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного шарда инстанса БД и выберите пункт **Вертикальное масштабирование**.
   1. Выберите нужную категорию и тип виртуальной машины.
   1. Нажмите кнопку **Подтвердить**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Увеличение размера диска {params[number=1.6;position=prefix;anchor=dbaas-clickhouse-increase-disk]}

<info>


Размер диска нельзя уменьшить.

</info>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Увеличьте размер диска, на котором хранятся данные:

   <tabs>
   <tablist>
   <tab>Конфигурация Single</tab>
   <tab>Конфигурация Кластер</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Выполните одно из действий:

      - Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного инстанса БД и выберите пункт **Изменить размер диска**.
      - Нажмите ![](../../../../../assets/more-icon.svg "inline") для хоста нужного инстанса БД и выберите пункт **Изменить размер диска**.

   1. Укажите новый размер диска.
   1. Нажмите кнопку **Сохранить**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   В этой конфигурации размер диска изменяется для всех хостов, входящих в шард.
   

   </info>

   1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного шарда инстанса БД и выберите пункт **Изменить размер диска**.
   1. Укажите новый размер диска.
   1. Нажмите кнопку **Подтвердить**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Настройка автомасштабирования размера диска {params[number=1.7;position=prefix;anchor=dbaas-clickhouse-disk-autoscaling]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Настройте автомасштабирование размера диска, на котором хранятся данные:

   <tabs>
   <tablist>
   <tab>Конфигурация Single</tab>
   <tab>Конфигурация Кластер</tab>
   </tablist>
   <tabpanel>
   
   

   1. Выполните одно из действий:

      - Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного инстанса БД и выберите пункт **Изменить автомасштабирование дисков**.
      - Нажмите ![](../../../../../assets/more-icon.svg "inline") для хоста нужного инстанса БД и выберите пункт **Изменить автомасштабирование дисков**.

   1. Включите или выключите опцию автомасштабирования дисков.
   1. Если опция автомасштабирования включена, задайте максимальный размер диска.
   1. Нажмите кнопку **Подтвердить**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   В этой конфигурации настройки автомасштабирования диска изменяются для всех хостов, входящих в шард.
   

   </info>

   1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного шарда инстанса БД и выберите пункт **Изменить автомасштабирование дисков**.
   1. Включите или выключите опцию автомасштабирования дисков.
   1. Если опция автомасштабирования включена, задайте максимальный размер диска.
   1. Нажмите кнопку **Подтвердить**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Удаление инстанса БД {params[number=1.8;position=prefix;anchor=dbaas-clickhouse-delete-instance]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Чтобы удалить инстанс БД:

   <tabs>
   <tablist>
   <tab>Конфигурация Single</tab>
   <tab>Конфигурация Кластер</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного инстанса БД и выберите пункт **Удалить**.
   1. Нажмите кнопку **Подтвердить**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного инстанса БД и выберите пункт **Удалить кластер**.
   1. Нажмите кнопку **Подтвердить**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>