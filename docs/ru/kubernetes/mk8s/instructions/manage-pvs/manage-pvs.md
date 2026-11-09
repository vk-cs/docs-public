# {heading(Управление постоянными томами (PV))[id=mk8s-manage-pvs]}

В сервисе Managed Containers вы можете управлять {linkto(../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs)[text=постоянными томами (PV)]}, созданными для кластеров Kubernetes: удалять их или перемещать из {linkto(../../concepts/cluster-generations#mk8s-cluster-generations-service-projects)[text=сервисного проекта]}, которым управляет платформа {var(cloud)}, в пользовательский проект. Перемещение позволяет не потерять доступ к данным на PV при удалении кластера. Подробнее о PV в кластерах в разделе {linkto(../../concepts/storage#mk8s-storage-pv-disks)[text=Хранилище в кластере]}.

Переместить или удалить PV можно, только если он не подключен к группе узлов. Группа узлов, к которой подключен PV, отображается для него в столбце **Принадлежит** в разделе **Кластеры Kubernetes** → **Диски PV**.

## {heading(Перемещение PV из сервисного проекта в пользовательский проект)[id=mk8s-manage-pvs-move-between-projects]}

{note:warn}
После переноса вернуть PV из пользовательского проекта в {linkto(../../concepts/cluster-generations#mk8s-cluster-generations-service-projects)[text=сервисный]} нельзя.
{/note}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет {var(cloud)}.
1. {linkto(../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select)[text=Выберите проект]}, где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Диски PV**.
1. Переместите PV из сервисного проекта в пользовательский проект одним из способов:

   - Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного PV и выберите пункт **Переместить диск в проект**.
   - Выберите нужный PV с помощью флажка и нажмите кнопку **Переместить диск**.

1. Подтвердите перемещение. 

После перемещения PV он больше не будет отображаться в разделе **Кластеры Kubernetes → Диски PV** и появится в разделе **Облачные вычисления → Диски**, где вы сможете {linkto(../../../../computing/iaas/instructions/volumes#iaas-volumes)[text=управлять]} им так же, как и любым другим диском.

## {heading(Удаление PV)[id=mk8s-manage-pvs-delete]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет {var(cloud)}.
1. {linkto(../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select)[text=Выберите проект]}, где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Диски PV**.
1. Выполните одно из действий:
   
   - Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного PV и выберите пункт **Удалить диск**.
   - Выберите нужный PV с помощью флажка и нажмите кнопку **Удалить диск**.

1. Подтвердите удаление.