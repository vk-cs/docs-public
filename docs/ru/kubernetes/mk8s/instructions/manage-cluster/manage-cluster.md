# Управление кластером {params[number=1;position=prefix;anchor=mk8s-manage-cluster]}

<warn>


Через сервис Managed Containers нельзя управлять кластерами [VK Data Platform](../../../../data-platform#data-platform-main). Для этого используйте раздел VK Data Platform личного кабинета VK Cloud.

</warn>

## Запустить или остановить кластер {params[number=1.1;position=prefix;anchor=mk8s-manage-cluster-start-stop]}

### Запустить кластер {params[number=1.1.1;position=prefix;anchor=mk8s-manage-cluster-start]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно запустить сразу несколько остановленных кластеров, выбрав их с помощью флажков.

Для запуска кластера:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Выберите с помощью флажка нужный кластер.
1. Нажмите кнопку **Запустить**.
1. Подтвердите выполнение операции.

</tabpanel>
</tabs>

### Остановить кластер {params[number=1.1.2;position=prefix;anchor=mk8s-manage-cluster-stop]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно остановить сразу несколько активных кластеров, выбрав их с помощью флажков.

Для остановки кластера:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Выберите с помощью флажка нужный кластер.
1. Нажмите кнопку **Остановить**.
1. Подтвердите выполнение операции.

</tabpanel>
</tabs>

## Получить информацию о кластере {params[number=1.2;position=prefix;anchor=mk8s-manage-cluster-get-info]}

Для запущенного и остановленного кластеров доступна разная информация.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Нажмите на имя нужного кластера. Откроется страница с информацией.

</tabpanel>
</tabs>

## Просмотреть дашборд состояния кластера {params[number=1.3;position=prefix;anchor=mk8s-manage-cluster-view-state]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
1. Нажмите на имя нужного кластера и перейдите на вкладку **Мониторинг**.

   Отобразится [дашборд](../../monitoring#mk8s-monitoring-dashboard) с данными о состоянии кластера:

   - ключевые индикаторы использования CPU, памяти, дисков и постоянных томов;
   - динамика потребления CPU и памяти, утилизация узлов и сетевой трафик;
   - контейнеры и тома, которые потребляют больше всего ресурсов или близки к исчерпанию лимитов.

1. Укажите период, за который нужно показать данные. Для этого выберите фиксированный период или задайте произвольный вручную или с помощью календаря.
1. Выберите из списка интересующие метрики и нажмите **Применить**. По умолчанию выбраны все метрики.

Подробнее о работе с графиками и оповещениями в Cloud Monitoring в разделах:

- [Управление дашбордами и графиками](../../../../monitoring-services/monitoring/instructions/manage-dashboards#monitoring-manage-dashboards);
- [Создание триггера](../../../../monitoring-services/alerting/instructions/triggers#alerting-triggers-add).

</tabpanel>
</tabs>

## Получить реквизиты для подключения к кластеру {params[number=1.4;position=prefix;anchor=mk8s-manage-cluster-get-requisites]}

Доступные реквизиты:

- файл конфигурации `kubectl`, чтобы иметь возможность управлять кластером Kubernetes из командной строки. 
- секрет для Headlamp (его можно получить только когда кластер запущен).

Эти процессы подробно описаны в разделе [Подключение к кластеру](../../connect#mk8s-connect).

## Изменить тип виртуальной машины для master-узлов {params[number=1.5;position=prefix;anchor=mk8s-manage-cluster-change-master-type]}

Эта операция подробно описана в разделе [Масштабирование узлов кластера](../scale#mk8s-instructions-scale). Ее можно выполнить, только когда кластер запущен.

## Установить метки для биллинга {params[number=1.6;position=prefix;anchor=mk8s-manage-cluster-labels]}


[Метки для биллинга](/ru/intro/billing/concepts/balance#billing-details-labels) — это пары ключ/значение, которые помогают анализировать расходы по ресурсам VK Cloud и разделять их на логические группы. Ключ отвечает за категорию, по которой вы группируете расходы (например, проект или среда), а значение — за показатель внутри этой категории. Метки отображаются в [гранулярном отчете](/ru/intro/billing/concepts/balance#billing-details) о потреблении ресурсов.

Метки можно установить только для уже существующих ресурсов. У ресурса может быть более одной метки.



<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Выберите проект, где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Добавить метки биллинга**.
1. Назначьте кластеру метку для биллинга одним из способов:

   
   
   - Добавьте новую метку: укажите ключ и значение метки и нажмите на значок ![ ](/ru/assets/plus-icon.svg "inline").
   - Используйте существующую метку: включите опцию **Показать созданные метки** и отметьте нужные метки.
   
   

1. Включите опцию **Добавить метки на все связанные сервисы ресурса**, чтобы эта метка наследовалась на все связанные с этим кластером ресурсы (например, ВМ и диски узлов). Так эта метка будет отображаться в гранулярном отчете не только в строке с этим кластером, но и в строках со всеми ресурсами, связанными с ним.
1. Нажмите кнопку **Добавить**.

</tabpanel>
</tabs>

## Удалить кластер {params[number=1.7;position=prefix;anchor=mk8s-manage-cluster-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько кластеров, выбрав их с помощью флажков.

Для удаления кластера:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Выполните одно из действий для нужного кластера:
   - Выберите с помощью флажка кластер, затем нажмите кнопку **Удалить**.
   - Нажмите ![](../../../../assets/more-icon.svg "inline") для кластера и выберите пункт **Удалить кластер**.
1. В появившемся окне:
   1. Выберите соответствующую опцию, если необходимо удалить кластер вместе с его дисками.
   1. Нажмите кнопку **Удалить кластер**.

</tabpanel>
</tabs>
