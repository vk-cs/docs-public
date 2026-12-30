# DRA Driver for NVIDIA GPUs {params[number=1;position=prefix;anchor=mk8s-install-advanced-dra]}

<warn>


Для работы аддона необходим Kubernetes [версии 1.34](../../../../concepts/versions/version-support#mk8s-version-support) или выше.

</warn>

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-dra-prep]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Установка аддона {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-dra-install]}

Аддон [DRA Driver for NVIDIA GPUs](../../../../concepts/addons-and-settings/addons#mk8s-addons-dra) работает на [worker-узлах с GPU](../../../../concepts/flavors#mk8s-flavors-gpu) , поэтому для него доступна только [установка на выделенные узлы](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features). Чтобы добавить worker-узлы с GPU в кластер, сначала [подключите](../../../../../../computing/gpu/connect#gpu-connect) сервис Cloud GPU.

1. Подготовьте выделенную группу worker-узлов для установки аддона, если это еще не сделано:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
    1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
    1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
    1. Найдите в списке нужный кластер.

    1. Убедитесь, что в кластере есть выделенная группа worker-узлов с GPU, на которых будут размещаться аддоны.

       Если такой группы нет — [добавьте ее](../../../manage-node-group#mk8s-manage-node-group-add-group).

    1. (Опционально) Если на узлах с GPU должны выполняться только те процессы, которые требуют ресурсов GPU, [задайте](../../../manage-node-group#mk8s-manage-node-group-labels-taints) ограничение (taint) для этой группы узлов:

        - эффект `NoSchedule`;
        - ключ `nvidia.com/gpu`;
        - значение `gpu`.

   
   
   </tabpanel>
   </tabs>

1. Установите аддон:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
    1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
    1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
    1. Нажмите на имя нужного кластера.
    1. Перейдите на вкладку **Аддоны**.
    1. Нажмите кнопку **Установить** на карточке аддона `dra-driver-nvidia-gpu` и нажмите кнопку **Установить аддон**.
    1. (Опционально) Отредактируйте:

        - выбранную версию;
        - название приложения;
        - название пространства имен, куда будет установлен аддон;
        - [код настройки аддона](#mk8s-install-advanced-dra-edit-code).
       
          <warn>

          
          Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
          

          </warn>

    1. Нажмите кнопку **Установить аддон**.

       Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>

1. (Опционально) [Познакомьтесь с официальной документацией по работе с DRA-драйвером для GPU](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/).

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-dra-edit-code]}

Полный код настройки аддона вместе с описанием полей доступен на [GitHub](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/blob/v0.5.0/deployments/helm/dra-driver-nvidia-gpu/values.yaml). 

<err>


Не удаляйте поле `"mcs.mail.ru/gpu-exists"` и его значение `true`.

Поле отвечает за установку плагина nfd-worker только на узлы с GPU. Если поле и значение удалить, nfd-worker будет установлен на все узлы кластера, что приведет к повышенному потреблению ресурсов.

</err>

После редактирования кода продолжите установку аддона.
