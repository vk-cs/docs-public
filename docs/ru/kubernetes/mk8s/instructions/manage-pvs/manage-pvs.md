# Управление постоянными томами (PV) {params[number=1;position=prefix;anchor=mk8s-manage-pvs]}

В сервисе Managed Containers вы можете управлять [постоянными томами (PV)](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs), созданными для кластеров Kubernetes: удалять их или перемещать из [сервисного проекта](../../concepts/cluster-generations#mk8s-cluster-generations-service-projects), которым управляет платформа VK Cloud, в пользовательский проект. Перемещение позволяет не потерять доступ к данным на PV при удалении кластера. Подробнее о PV в кластерах в разделе [Хранилище в кластере](../../concepts/storage#mk8s-storage-pv-disks).

Переместить или удалить PV можно, только если он не подключен к группе узлов. Группа узлов, к которой подключен PV, отображается для него в столбце **Принадлежит** в разделе **Кластеры Kubernetes** → **Диски PV**.

## Перемещение PV из сервисного проекта в пользовательский проект {params[number=1.1;position=prefix;anchor=mk8s-manage-pvs-move-between-projects]}

<warn>


После переноса вернуть PV из пользовательского проекта в [сервисный](../../concepts/cluster-generations#mk8s-cluster-generations-service-projects) нельзя.

</warn>

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Диски PV**.
1. Переместите PV из сервисного проекта в пользовательский проект одним из способов:

   - Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного PV и выберите пункт **Переместить диск в проект**.
   - Выберите нужный PV с помощью флажка и нажмите кнопку **Переместить диск**.

1. Подтвердите перемещение. 

После перемещения PV он больше не будет отображаться в разделе **Кластеры Kubernetes → Диски PV** и появится в разделе **Облачные вычисления → Диски**, где вы сможете [управлять](../../../../computing/iaas/instructions/volumes#iaas-volumes) им так же, как и любым другим диском.

## Удаление PV {params[number=1.2;position=prefix;anchor=mk8s-manage-pvs-delete]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Диски PV**.
1. Выполните одно из действий:
   
   - Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного PV и выберите пункт **Удалить диск**.
   - Выберите нужный PV с помощью флажка и нажмите кнопку **Удалить диск**.

1. Подтвердите удаление.