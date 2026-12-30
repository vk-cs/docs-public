# Управление группой worker-узлов {params[number=1;position=prefix;anchor=mlspark-instructions-manage-node-group]}

## Добавление группы worker-узлов {params[number=1.1;position=prefix;anchor=mlspark-instructions-manage-node-group-add]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Добавить группу узлов**.
1. Задайте [настройки](/ru/kubernetes/mk8s/instructions/manage-node-group) для группы узлов.
1. Подтвердите выполнение операции.

</tabpanel>
</tabs>

## Настройка параметров масштабирования {params[number=1.2;position=prefix;anchor=mlspark-instructions-manage-node-group-scaling-params]}

Размер группы worker-узлов можно изменить вручную или настроить автоматическое масштабирование. Эти операции подробно описаны в разделе [Масштабирование узлов кластера](/ru/kubernetes/k8s/concepts/scale).
