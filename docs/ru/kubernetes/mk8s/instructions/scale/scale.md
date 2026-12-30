# Масштабирование узлов кластера {params[number=1;position=prefix;anchor=mk8s-instructions-scale]}

В сервисе Managed Containers вы можете выполнить [масштабирование кластера Kubernetes](../../concepts/scale#mk8s-scale) вручную или настроить автоматическое масштабирование, чтобы адаптировать кластер к меняющимся потребностям рабочих нагрузок ([workloads](https://kubernetes.io/docs/concepts/workloads/)).

## Вертикальное масштабирование {params[number=1.1;position=prefix;anchor=mk8s-instructions-scale-vertical]}

Такой тип масштабирования применим для master-узлов и групп worker-узлов. В процессе масштабирования изменяются [шаблоны виртуальных машин](../../concepts/flavors#mk8s-flavors) для узлов кластера, количество узлов остается прежним. Если необходимо изменить количество worker-узлов в группе, [выполните горизонтальное масштабирование](#mk8s-instructions-scale-horizontal).

### Масштабирование master-узлов {params[number=1.1.1;position=prefix;anchor=mk8s-instructions-scale-vertical-master-nodes]}

1. [Изучите, как работает механизм вертикального масштабирования](../../concepts/scale#mk8s-scale).

1. [Убедитесь](../../../../tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas), что хватает квот для масштабирования.

1. Выполните масштабирование.

   <warn>

   
   В процессе масштабирования виртуальные машины, на которых размещены master-узлы, будут последовательно перезапущены.

   Если кластер [содержит один master-узел](../../concepts/architecture#mk8s-architecture-topology), то Kubernetes API будет недоступен в ходе масштабирования.
   

   </warn>

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
   1. [Убедитесь](../manage-cluster#mk8s-manage-cluster-start), что нужный кластер запущен.
   1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Изменить тип виртуальной машины Master**.
   1. Выберите категорию виртуальной машины, чтобы отфильтровать список доступных [шаблонов конфигураций](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor).

      <info>

      
      Шаблоны с высокопроизводительными CPU доступны по запросу в {ifndef(v1-cloud)}[техническую поддержку](/ru/contacts). Чтобы воспользоваться этими шаблонами, выберите опцию **Высокопроизводительные CPU**.
{/ifndef}


      Подробнее в разделе [Доступные вычислительные ресурсы](../../concepts/flavors#mk8s-flavors-vm-flavor).
      

      </info>

   1. Выберите нужный шаблон виртуальной машины из выпадающего списка.
   1. Нажмите кнопку **Сохранить**.

   
   
   </tabpanel>
   </tabs>

### Масштабирование групп worker-узлов {params[number=1.1.2;position=prefix;anchor=mk8s-instructions-scale-vertical-worker-nodes]}

1. [Изучите, как работает механизм вертикального масштабирования](../../concepts/scale#mk8s-scale).

1. Подготовьтесь к масштабированию:

   1. [Убедитесь](../../../../tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas), что хватает квот для масштабирования.
   1. Если вы планируете сократить объем вычислительных ресурсов, то убедитесь, что итогового объема ресурсов в группе worker-узлов будет достаточно для размещения рабочей нагрузки.
   1. Убедитесь, что для рабочей нагрузки настроена репликация и реплики распределены по нескольким worker-узлам из группы узлов.

      Если в группе узлов есть только один worker-узел, [увеличьте количество узлов в группе](#mk8s-instructions-scale-horizontal) и настройте репликацию, если это возможно.

1. Выполните масштабирование.

   <warn>

   
   В процессе масштабирования виртуальные машины, на которых размещены worker-узлы, будут последовательно перезапущены.

   Рабочие нагрузки, для которых не была настроена репликация, будут недоступны в ходе масштабирования.
   

   </warn>

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
   1. [Убедитесь](../manage-cluster#mk8s-manage-cluster-start), что нужный кластер запущен.
   1. Найдите нужную группу узлов в этом кластере.
   1. Нажмите ![](../../../../assets/more-icon.svg "inline") для этой группы узлов и выберите пункт **Изменить тип виртуальной машины**.
   1. Выберите категорию виртуальной машины, чтобы отфильтровать список доступных [шаблонов конфигураций](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor). 

      <info>

      
      Шаблоны с высокопроизводительными CPU доступны по запросу в {ifndef(v1-cloud)}[техническую поддержку](/ru/contacts). Чтобы воспользоваться этими шаблонами, выберите опцию **Высокопроизводительные CPU**.
{/ifndef}


      Подробнее в разделе [Доступные вычислительные ресурсы](../../concepts/flavors#mk8s-flavors-vm-flavor).
      

      </info>

   1. Выберите нужный шаблон виртуальной машины из выпадающего списка.
   1. Нажмите кнопку **Сохранить**.

   
   
   </tabpanel>
   </tabs>

## Горизонтальное масштабирование {params[number=1.2;position=prefix;anchor=mk8s-instructions-scale-horizontal]}

Такой тип масштабирования применим для групп worker-узлов. В процессе масштабирования изменяется количество worker-узлов в группе, [шаблоны виртуальных машин](../../concepts/flavors#mk8s-flavors) для worker-узлов остаются прежними. Если необходимо изменить эти шаблоны для master-узлов или worker-узлов, [выполните вертикальное масштабирование](#mk8s-instructions-scale-vertical).

### Масштабирование групп worker-узлов {params[number=1.2.1;position=prefix;anchor=mk8s-instructions-scale-horizontal-worker-nodes]}

1. [Изучите, как работает механизм горизонтального масштабирования](../../concepts/scale#mk8s-scale).

1. [Убедитесь](../../../../tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas), что хватает квот для масштабирования.

1. Выполните масштабирование:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
   1. [Убедитесь](../manage-cluster#mk8s-manage-cluster-start), что нужный кластер запущен.
   1. Найдите нужную группу узлов в этом кластере.
   1. Нажмите ![](../../../../assets/more-icon.svg "inline") для этой группы узлов и выберите пункт **Настройки масштабирования**.
   1. В появившемся окне:

      1. Убедитесь, что опция **Включить автомасштабирование** выключена.
      1. Задайте нужное количество узлов. Его можно изменять как в большую, так и в меньшую сторону.
      1. Нажмите кнопку **Сохранить изменения**.

   
   
   </tabpanel>
   </tabs>

### Настройка автоматического масштабирования групп worker-узлов {params[number=1.2.2;position=prefix;anchor=mk8s-instructions-scale-horizontal-autoscaling-worker-nodes]}

1. [Изучите, как работает механизм горизонтального масштабирования](../../concepts/scale#mk8s-scale).

1. [Убедитесь](../../../../tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas), что хватает квот для масштабирования.

1. Настройте автоматическое масштабирование:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
   1. [Убедитесь](../manage-cluster#mk8s-manage-cluster-start), что нужный кластер запущен.
   1. Найдите нужную группу узлов в этом кластере.
   1. Нажмите ![](../../../../assets/more-icon.svg "inline") для этой группы узлов и выберите пункт **Настройки масштабирования**.
   1. В появившемся окне:

      1. Убедитесь, что опция **Включить автомасштабирование** включена.
      1. Задайте минимальное и максимальное количество узлов. В этих пределах будет происходить масштабирование.
      1. Нажмите кнопку **Сохранить изменения**.

   
   
   </tabpanel>
   </tabs>