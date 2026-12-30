# GPU Operator {params[number=1;position=prefix;anchor=k8s-install-advanced-gpu-operator]}


## Подготовительные шаги {params[number=1.1;position=prefix;anchor=k8s-install-advanced-gpu-operator-prep]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Установка аддона {params[number=1.2;position=prefix;anchor=k8s-install-advanced-gpu-operator-install]}

Аддон [GPU Operator](../../../../concepts/addons-and-settings/addons#k8s-addons-gpu-operator) работает на worker-узлах с GPU, поэтому для него доступна только [установка на выделенные узлы](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features). Чтобы иметь возможность добавлять в кластер worker-узлы с GPU, [подключите](https://cloud.vk.ru/cloud-gpu/) сервис Cloud GPU.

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

      Если такой группы нет — [добавьте ее](../../../manage-node-group#k8s-manage-node-group-add-group).

   1. (Опционально) Если на узлах с GPU должны выполняться только те процессы, которые требуют ресурсов GPU, [задайте](../../../manage-node-group#k8s-manage-node-group-labels-taints) ограничение (taint) для этой группы узлов:
   

      - эффект `NoSchedule`;
      - ключ `nvidia.com`;
      - значение `gpu`.

   
   
   </tabpanel>
   </tabs>
   

1. Установите аддон:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   <tab>Terraform</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   
   1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
   1. Нажмите на имя нужного кластера.
   1. Перейдите на вкладку **Аддоны**.
   1. Нажмите кнопку **Установить** на карточке аддона `gpu-operator` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - выбранную версию;
      - название приложения;
      - название пространства имен, куда будет установлен аддон;
      - [код настройки аддона](#k8s-install-advanced-gpu-operator-edit-code).

        <warn>

        
        Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
        

        </warn>
   

   1. Нажмите кнопку **Установить аддон**.

      Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. [Установите Terraform и настройте окружение](../../../../../../tools-for-using-services/terraform/quick-start), если это еще не сделано.
   1. Добавьте в ваши конфигурационные файлы Terraform, которые описывают кластер:

      - ресурс [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_addon.md);
      - источник данных [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md);
      - источник данных [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md).

      При необходимости адаптируйте приведенные по ссылкам примеры использования ресурсов и источников под свою задачу и конфигурацию Terraform.

   1. Убедитесь, что конфигурационные файлы корректны и содержат нужные изменения:

      ```console
      terraform validate && terraform plan
      ```

   1. Примените изменения:

      ```console
      terraform apply
      ```

   
   
   </tabpanel>
   </tabs>
   

1. (Опционально) [Познакомьтесь с официальной документацией NVIDIA по работе с аддоном](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html).

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=k8s-install-advanced-gpu-operator-edit-code]}

Полный код настройки аддона вместе с описанием полей доступен на [GitHub](https://github.com/NVIDIA/k8s-device-plugin?tab=readme-ov-file#nvidia-device-plugin-for-kubernetes).

<err>


Не удаляйте поле `"mcs.mail.ru/gpu-exists"` и его значение `true`.

Поле отвечает за установку плагина nfd-worker только на узлы с GPU. Если поле и значение удалить, nfd-worker и сопутствующие ему плагины будут установлены на все узлы кластера, что приведет к повышенному потреблению ресурсов.

</err>

После редактирования кода [продолжите установку аддона](#k8s-install-advanced-gpu-operator-install).