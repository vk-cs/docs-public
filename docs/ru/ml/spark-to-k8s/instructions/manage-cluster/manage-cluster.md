# Управление кластером Spark {params[number=1;position=prefix;anchor=mlspark-instructions-manage-cluster]}

## Запуск кластера {params[number=1.1;position=prefix;anchor=mlspark-instructions-manage-cluster-launch]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **ML Platform** → **Spark в k8s**.
1. Выполните одно из действий:
   - Выберите с помощью флажка нужный кластер, затем нажмите кнопку **Запустить**. Это групповая операция: при необходимости можно запустить сразу несколько остановленных кластеров, выбрав их с помощью флажков.
   - Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Запустить**.
1. Подтвердите выполнение операции.

</tabpanel>
</tabs>

## Остановка кластера {params[number=1.2;position=prefix;anchor=mlspark-instructions-manage-cluster-stop]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **ML Platform** → **Spark в k8s**.
1. Выполните одно из действий:
   - Выберите с помощью флажка нужный кластер, затем нажмите кнопку **Остановить**. Это групповая операция: при необходимости можно остановить сразу несколько активных кластеров, выбрав их с помощью флажков.
   - Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Остановить**.
1. Подтвердите выполнение операции.

</tabpanel>
</tabs>

## Получение информации о кластере {params[number=1.3;position=prefix;anchor=mlspark-instructions-manage-cluster-get-info]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **ML Platform** → **Spark в k8s**.
1. Нажмите на имя нужного кластера.

</tabpanel>
</tabs>

## Изменение типа виртуальной машины для master-узлов {params[number=1.4;position=prefix;anchor=mlspark-instructions-manage-cluster-change-vmtype]}

<warn>

Изменить тип виртуальной машины можно, только когда кластер запущен.

</warn>

Процесс изменения подробно описан в разделе [Масштабирование узлов кластера](/ru/kubernetes/k8s/concepts/scale).

## Подключение к кластеру {params[number=1.5;position=prefix;anchor=mlspark-instructions-manage-cluster-connect]}

<warn>

Не используйте для подключения к кластеру файл конфигурации kubectl и ключевую пару.

</warn>

Чтобы подключиться к кластеру, используйте токены доступа в личном кабинете VK Cloud или библиотеке Cloud ML Platform. Процесс создания токенов подробно описан в разделе [Аутентификация и авторизация](/ru/ml/spark-to-k8s/ml-platform-library/authz).

## Удаление кластера {params[number=1.6;position=prefix;anchor=mlspark-instructions-manage-cluster-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **ML Platform** → **Spark в k8s**.
1. Выполните одно из действий:
   - Выберите с помощью флажка нужный кластер, затем нажмите кнопку **Удалить**. Это групповая операция: при необходимости можно удалить сразу несколько кластеров, выбрав их с помощью флажков.
   - Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Удалить**.
1. Подтвердите выполнение операции.

</tabpanel>
</tabs>
