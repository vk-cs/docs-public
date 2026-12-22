# Ingress NGINX {params[number=1;position=prefix;anchor=k8s-install-advanced-ingress]}


## Подготовительные шаги {params[number=1.1;position=prefix;anchor=k8s-install-advanced-ingress-prep]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Установка аддона {params[number=1.2;position=prefix;anchor=k8s-install-advanced-ingress-install]}

<warn>


При установке аддона для него будет создан [стандартный балансировщик нагрузки](../../../../../../networks/balancing/concepts/about#balancing-load-balancer-types). Использование балансировщика [тарифицируется](../../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

Для аддона доступно [несколько вариантов установки](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features).

<tabs>
<tablist>
<tab>Стандартная установка</tab>
<tab>Установка на выделенные worker-узлы</tab>
<tab>Быстрая установка</tab>
</tablist>
<tabpanel>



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
   1. Нажмите кнопку **Установить** на карточке аддона `ingress-nginx` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - название приложения;
      - название пространства имен, куда будет установлен аддон;
      - [код настройки аддона](#k8s-install-advanced-ingress-edit-code).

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

      При необходимости адаптируйте приведенные по ссылкам примеры использования ресурсов и источников под свою задачу и конфигурацию Terraform. Например, вы можете отредактировать код настройки аддона, изменив ресурс `vkcs_kubernetes_addon`.

      <warn>

      
      Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
      

      </warn>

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

1. [Получите IP-адрес балансировщика](#k8s-install-advanced-ingress-get-ip).

</tabpanel>
<tabpanel>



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

   1. Убедитесь, что в кластере есть выделенная группа worker-узлов, на которых будут размещаться аддоны.

      Если такой группы нет — [добавьте ее](../../../manage-node-group#k8s-manage-node-group-add-group).

   1. [Задайте](../../../manage-node-group#k8s-manage-node-group-labels-taints) для этой группы узлов, если это еще не сделано:

      - **Метку (label)**: ключ `addonNodes`, значение `dedicated`.
      - **Ограничение (taint)**: эффект `NoSchedule`, ключ `addonNodes`, значение `dedicated`.

   
   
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
   1. Нажмите кнопку **Установить** на карточке аддона `ingress-nginx` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - название приложения;
      - название пространства имен, куда будет установлен аддон;
      - [код настройки аддона](#k8s-install-advanced-ingress-edit-code).

   1. Задайте нужные исключения (tolerations) и селекторы узлов (nodeSelector) в коде настройки аддона:

      <tabs>
      <tablist>
      <tab>Исключения</tab>
      <tab>Селекторы узлов</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```yaml
      tolerations:
        - key: "addonNodes"
          operator: "Equal"
          value: "dedicated"
          effect: "NoSchedule"
      ```

      Задайте это исключение для полей:

      - `controller.tolerations`;
      - `defaultBackend.tolerations`.

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```yaml
      nodeSelector:
        addonNodes: dedicated
      ```

      Задайте этот селектор для полей:

      - `controller.nodeSelector`;
      - `defaultBackend.nodeSelector`.

      
      
      </tabpanel>
      </tabs>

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

   1. Задайте нужные исключения (tolerations) и селекторы узлов (nodeSelector) в коде настройки аддона, изменив ресурс `vkcs_kubernetes_addon`. При установке аддона все ресурсы Kubernetes с этими селекторами и исключениями будут размещены на выделенной группе узлов, подготовленной ранее.

      <tabs>
      <tablist>
      <tab>Исключения</tab>
      <tab>Селекторы узлов</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```yaml
      tolerations:
         - key: "addonNodes"
            operator: "Equal"
            value: "dedicated"
            effect: "NoSchedule"
      ```

      Задайте это исключение для полей:

         - `controller.tolerations`;
         - `defaultBackend.tolerations`.

      
      
      </tabpanel>
      <tabpanel>
      
      
      
       ```yaml
      nodeSelector:
         addonNodes: dedicated
      ```

      Задайте этот селектор узлов для полей:

         - `controller.nodeSelector`;
         - `defaultBackend.nodeSelector`.

      
      
      </tabpanel>
      </tabs>

      <warn>

      
      Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
      

      </warn>

   1. (Опционально) Если вы используете примеры по ссылкам выше, адаптируйте их под свою задачу и конфигурацию Terraform.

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

1. [Получите IP-адрес балансировщика](#k8s-install-advanced-ingress-get-ip).

</tabpanel>
<tabpanel>



<info>


При быстрой установке код настройки аддона не редактируется. Будет создан балансировщик нагрузки с Floating IP-адресом, и Ingress-контроллер будет доступен из интернета.

Если это вам не подходит, выполните **стандартную установку** или **установку на выделенные worker-узлы**.

</info>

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
   1. Нажмите кнопку **Установить** на карточке аддона `ingress-nginx` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - название приложения;
      - название пространства имен, куда будет установлен аддон;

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

1. [Получите IP-адрес балансировщика](#k8s-install-advanced-ingress-get-ip).

</tabpanel>
</tabs>

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=k8s-install-advanced-ingress-edit-code]}

<info>


- Редактирование кода аддона применимо для стандартной установки и установки на выделенные worker-узлы.
- Полный код настройки аддона вместе с описанием полей доступен на [GitHub](https://github.com/kubernetes/ingress-nginx/blob/main/charts/ingress-nginx/values.yaml).

</info>

### Изменение типа балансировщика для Ingress-контроллера {params[number=1.3.1;position=prefix;anchor=k8s-install-advanced-ingress-change-balancer]}

При установке аддона с параметрами по умолчанию создается балансировщик нагрузки с Floating IP-адресом, и Ingress-контроллер будет доступен из интернета.

Чтобы Ingress-контроллер не был доступен из интернета, укажите аннотацию, согласно которой будет создан внутренний балансировщик нагрузки:

```yaml
---
service:
  annotations:
    {
      "loadbalancer.openstack.org/proxy-protocol": "true",
      "service.beta.kubernetes.io/openstack-internal-load-balancer": "true",
    }
```

После редактирования кода [продолжите установку аддона](#k8s-install-advanced-ingress-install).

### Запрет удаления узла Ingress-контроллера модулем Autoscaler {params[number=1.3.2;position=prefix;anchor=k8s-install-advanced-ingress-delete-prohibition]}

Модуль Autoscaler автоматически масштабирует кластер: добавляет узлы при увеличении нагрузки, удаляет — при уменьшении. Чтобы запретить модулю удалять узел, на котором работает под аддона, нужно прописать запрет на удаление в аннотации пода:

```yaml
controller:
  podAnnotations:
    cluster-autoscaler.kubernetes.io/safe-to-evict: "false"
```

После редактирования кода [продолжите установку аддона](#k8s-install-advanced-ingress-install).

## Получение IP-адреса балансировщика {params[number=1.4;position=prefix;anchor=k8s-install-advanced-ingress-get-ip]}

<info>


Далее используется имя сервиса `ingress-nginx` и пространство имен `ingress-nginx`. Если при добавлении аддона были выбраны другие параметры, скорректируйте команды.

</info>

<tabs>
<tablist>
<tab>Kubernetes Dashboard</tab>
<tab>kubectl</tab>
</tablist>
<tabpanel>



1. [Подключитесь к кластеру](../../../../connect/k8s-dashboard#k8s-k8s-dashboard) с помощью Kubernetes Dashboard.
1. В выпадающем списке рядом слева от строки поиска выберите пространство имен `ingress-nginx`.
1. Перейдите в раздел меню **Service → Services**.
1. Найдите в списке сервисов `ingress-nginx-controller` типа `LoadBalancer`.

   В столбце **External Endpoints** будет отображен Floating IP-адрес, назначенный балансировщику.

</tabpanel>
<tabpanel>



1. [Убедитесь](../../../../connect/kubectl#k8s-kubectl-check-connection), что вы можете подключиться к кластеру с помощью `kubectl`.

1. Выполните команду:

   ```console
   kubectl get svc ingress-nginx-controller -n ingress-nginx
   ```

   В столбце `EXTERNAL-IP` будет отображен Floating IP-адрес, назначенный балансировщику.

</tabpanel>
</tabs>