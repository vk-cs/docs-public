# Docker Registry {params[number=1;position=prefix;anchor=k8s-install-advanced-registry]}

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=k8s-install-advanced-registry-prepare]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

1. [Создайте](../../../../../../storage/s3/instructions/buckets/create-bucket) в VK Object Storage бакет, который будет использоваться для хранения Docker-образов.

   При создании выберите:

   - **Класс хранения:** `Hotbox`.
   - **Настройка ACL по умолчанию:** `private`.

   Запишите имя бакета.

1. Добавьте ключ для доступа к этому бакету:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
   1. Перейдите в раздел **Объектное хранилище → Бакеты**.
   1. Нажмите на имя созданного бакета.
   1. Перейдите на вкладку **Ключи**.
   1. Нажмите кнопку **Добавить ключ**.
   1. Задайте любое имя ключа.
   1. Прочие настройки оставьте без изменений.
   1. Нажмите кнопку **Создать**.

   
   
   </tabpanel>
   </tabs>

   Запишите значения **Access Key ID** и **Secret Key**.

1. Создайте зашифрованную пару логин\пароль для авторизации в реестре Docker, выполнив команду:

   ```console
   docker run --entrypoint htpasswd registry:2.7.0 -Bbn <ЛОГИН> <ПАРОЛЬ>
   ```

   Запишите вывод команды (в формате `<ЛОГИН>:<ЗАШИФРОВАННЫЙ_ПАРОЛЬ>`).

1. [Добавьте](../../../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-add) Floating IP-адрес или [найдите](../../../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-view) существующий непривязанный Floating IP-адрес.

   Запишите этот IP-адрес. Он будет использоваться для доступа к реестру Docker.

## Установка аддона {params[number=1.2;position=prefix;anchor=k8s-install-advanced-registry-install]}

<warn>


При установке аддона для него будет создан [стандартный балансировщик нагрузки](../../../../../../networks/balancing/concepts/about#balancing-load-balancer-types). Использование балансировщика [тарифицируется](../../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

Для аддона доступно [несколько вариантов установки](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features):

- стандартная установка;
- установка на выделенные worker-узлы.

<tabs>
<tablist>
<tab>Стандартная установка</tab>
<tab>Установка на выделенные worker-узлы</tab>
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
   1. Нажмите кнопку **Установить** на карточке аддона `docker-registry` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - название приложения;
      - название пространства имен, куда будет установлен аддон.

   1. Отредактируйте [код настройки аддона](#k8s-install-advanced-registry-edit-code).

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

1. [Получите данные для доступа к реестру](#k8s-install-advanced-registry-connect).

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
   1. Нажмите кнопку **Установить** на карточке аддона `docker-registry` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - название приложения;
      - название пространства имен, куда будет установлен аддон;

   1. Отредактируйте [код настройки аддона](#k8s-install-advanced-registry-edit-code).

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

      Задайте это исключение для поля `tolerations`.

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```yaml
      nodeSelector:
        addonNodes: dedicated
      ```

      Задайте этот селектор для поля `nodeSelector`.

      
      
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

1. [Получите данные для доступа к реестру](#k8s-install-advanced-registry-connect).

</tabpanel>
</tabs>

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=k8s-install-advanced-registry-edit-code]}

<info>


- При редактировании кода настройки аддона воспользуйтесь сведениями, [полученными ранее](#k8s-install-advanced-registry-prepare).
- Полный код настройки аддона вместе с описанием полей доступен на [GitHub](https://github.com/twuni/docker-registry.helm/blob/main/values.yaml).

</info>

Задайте:

1. Реквизиты для авторизации в реестре Docker:

   ```yaml
   secrets:
     htpasswd: "<ЛОГИН>:<ЗАШИФРОВАННЫЙ_ПАРОЛЬ>"
   ```

1. Реквизиты для доступа к бакету для хранения Docker-образов:

   ```yaml
   secrets:
     s3:
       secretRef: ""
       accessKey: "<ACCESS_KEY_ID>"
       secretKey: "<SECRET_KEY>"
   ```

   ```yaml
   s3:
     bucket: <ИМЯ_БАКЕТА>
   ```

1. IP-адрес для балансировщика, через который будет предоставляться доступ к сервису:

   ```yaml
   service:
     name: registry
     type: LoadBalancer
     loadBalancerIP: <FLOATING_IP-АДРЕС>
   ```

После редактирования кода [продолжите установку аддона](#k8s-install-advanced-registry-install).

## Подключение к реестру {params[number=1.4;position=prefix;anchor=k8s-install-advanced-registry-connect]}

1. Запишите данные, которые использовались в коде настройки аддона при его установке:

   - Логин.
   - Пароль.
   - IP-адрес реестра. URL реестра Docker будет иметь следующий вид: `<IP-АДРЕС>:5000`.

1. [Подключитесь](../../../../connect/docker-registry#k8s-docker-registry) к реестру Docker.