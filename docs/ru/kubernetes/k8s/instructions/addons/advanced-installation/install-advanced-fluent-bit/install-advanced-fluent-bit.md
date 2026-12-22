# Fluent Bit {params[number=1;position=prefix;anchor=k8s-install-advanced-fluent-bit]}

<info>


Этот аддон доступен только для кластеров [первого поколения](../../../../concepts/cluster-generations#k8s-cluster-generations).

</info>

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=k8s-install-advanced-fluent-bit-prep]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Установка аддона {params[number=1.2;position=prefix;anchor=k8s-install-advanced-fluent-bit-install]}

Для аддона доступен только [стандартный вариант установки](../../../../concepts/addons-and-settings/addons#k8s-addons-install-features).

Аддон будет установлен в виде контроллера [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) на все узлы кластера, включая master-узлы.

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
   1. Нажмите кнопку **Установить** на карточке аддона `fluent-bit` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - выбранную версию;
      - название приложения;
      - название пространства имен, куда будет установлен аддон.
   1. Отредактируйте [код настройки аддона](#k8s-install-advanced-fluent-bit-edit-code): в секции `Output` задайте параметры доставки логов в выбранный сервис. Другие параметры оставьте на свое усмотрение.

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

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=k8s-install-advanced-fluent-bit-edit-code]}

Полный код настройки аддона вместе с описанием полей доступен:

- в личном кабинете;
- в атрибуте `configuration_values` из источника данных [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md), если используется Terraform.

Установка аддона невозможна без редактирования кода настройки — обязательно нужно задать параметры доставки логов:

1. В секции `Output` кода задайте параметры доставки в выбранный сервис.

   <details>
   <summary>Пример для настройки доставки логов в Elasticsearch</summary>


   <!-- prettier-ignore -->
   ```yaml
   outputs: |
      [OUTPUT]
         Name es
         Match k8s.*
         Host XX.XX.XX.XX
         Logstash_Format On
         Logstash_Prefix k8s
         Logstash_Prefix_Key $kubernetes['pod_name']
         Retry_Limit False
         TLS off
         TLS.debug 4
         TLS.verify off
         Suppress_Type_Name on
         Trace_Error On
         Trace_Output Off
         Replace_Dots On

      [OUTPUT]
         Name es
         Match host.*
         Host XX.XX.XX.XX
         Logstash_Format On
         Logstash_Prefix host
         Logstash_Prefix_Key $_HOSTNAME
         Retry_Limit False
         TLS off
         TLS.debug 4
         TLS.verify off
         Suppress_Type_Name on
         Trace_Error On
         Trace_Output Off
         Replace_Dots On
   ```
   Подробно о параметрах для Elasticsearch читайте в [разделе официальной документации](https://docs.fluentbit.io/manual/pipeline/outputs/elasticsearch).

   
   </details>

   <details>
   <summary>Пример для настройки доставки логов в Loki </summary>


   <!-- prettier-ignore -->
   ```yaml
   outputs: |
      [OUTPUT]
         Name loki
         host XX.XX.XX.XX
         match k8s.*
         labels source=kubernetes, pod=$kubernetes['pod_name'], namespace=$kubernetes['namespace_name']

      [OUTPUT]
         Name loki
         host XX.XX.XX.XX
         match host.*
         labels source=systemd, host=$_HOSTNAME, service=$_SYSTEMD_UNIT
   ```

   Подробно о параметрах для Loki читайте в [официальной документации Fluent Bit](https://docs.fluentbit.io/manual/pipeline/outputs/loki).

   
   </details>

1. (Опционально) Отредактируйте другие параметры кода настройки. Подробнее о параметрах  конфигурационного файла читайте в [официальной документации Fluent Bit](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/classic-mode/configuration-file). Также на [GitHub](https://github.com/fluent/helm-charts/blob/main/charts/fluent-bit/values.yaml) доступен пример кода настройки Fluent Bit.

   <warn>

   
   Не удаляйте поля, которые требуются для корректной установки и работы аддона, или заданные в этих полях значения.

   В коде настройки аддона есть комментарии, позволяющие найти такие поля.
   

   </warn>

1. По завершении редактирования кода [продолжите установку аддона](#k8s-install-advanced-fluent-bit-install).

Подробнее о пайплайне можно прочитать в [официальной документации](https://docs.fluentbit.io/manual/pipeline).