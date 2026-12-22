# Управление аддонами {params[number=1;position=prefix;anchor=k8s-manage-addons]}

[Аддоны](../../../concepts/addons-and-settings/addons#k8s-addons) для кластеров Kubernetes сервиса Managed Containers можно установить и при [создании кластера с помощью Terraform](../../create-cluster/create-terraform#k8s-create-terraform), и в уже существующий кластер. Установленные аддоны можно просматривать и удалять.


## Просмотр аддонов {params[number=1.1;position=prefix;anchor=k8s-manage-addons-view]}

### Доступные для установки аддоны {params[number=1.1.1;position=prefix;anchor=k8s-manage-addons-available]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
1. Нажмите на имя нужного кластера.
1. Перейдите на вкладку **Аддоны**.

   Если в кластере нет установленных аддонов, карточки доступных аддонов будут показаны на этой вкладке в блоке **Доступные аддоны**.
   Если в кластере есть установленные аддоны, нажмите кнопку **Добавить аддон** и посмотрите карточки доступных аддонов.

1. Нажмите на значок ![Информация](./assets/info_icon.svg "inline") на карточке аддона, чтобы посмотреть подробную информацию о нем.

</tabpanel>
<tabpanel>



1. [Установите Terraform и настройте окружение](../../../../../tools-for-using-services/terraform/quick-start), если это еще не сделано.
1. Создайте конфигурационный файл Terraform, указав ID кластера в блоке [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md).
1. Примените конфигурацию для источника данных `vkcs_kubernetes_addons` с помощью команды:

   ```console
   terraform apply -target="data.vkcs_kubernetes_addons.<имя ресурса кластера в файле конфигурации Terraform>"
   ```

1. Выполните команду:

   ```console
   terraform state show data.vkcs_kubernetes_addons.<имя ресурса кластера в файле конфигурации Terraform>
   ```

1. Посмотрите доступную информацию в выводе команды.

</tabpanel>
</tabs>

### Установленные аддоны {params[number=1.1.2;position=prefix;anchor=k8s-manage-addons-installed]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
1. Нажмите на имя нужного кластера.
1. Перейдите на вкладку **Аддоны**.

   Установленные аддоны будут перечислены в таблице.
   Также в таблице приведены:

   - Информация о статусе аддона: `Устанавливается`, `Установлено`, `Ошибка`, `Удаляется`.
   - Дополнительная информация об аддоне.

</tabpanel>
<tabpanel>



1. [Установите Terraform и настройте окружение](../../../../../tools-for-using-services/terraform/quick-start), если это еще не сделано.
1. Создайте конфигурационный файл Terraform, указав ID кластера в блоке [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md).
1. Примените конфигурацию для источника данных `vkcs_kubernetes_addon` с помощью команды:

   ```console
   terraform apply -target="data.vkcs_kubernetes_addon.<имя ресурса кластера в файле конфигурации Terraform>"
   ```

1. Выполните команду:

   ```console
   terraform state show data.vkcs_kubernetes_addon.<имя ресурса кластера в файле конфигурации Terraform>
   ```

1. Посмотрите доступную информацию в выводе команды.

</tabpanel>
</tabs>

## Установка аддона {params[number=1.2;position=prefix;anchor=k8s-manage-addons-install]}

<warn>


При установке аддонов Docker Registry и Ingress NGINX для них будут созданы [стандартные балансировщики нагрузки](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types).

Использование балансировщиков [тарифицируется](../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

Процедура установки аддонов рассматривается в [соответствующем разделе](../advanced-installation#k8s-advanced-installation).

## Редактирование кода аддона {params[number=1.3;position=prefix;anchor=k8s-manage-addons-edit-code]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
1. Нажмите на имя нужного кластера.
1. Перейдите на вкладку **Аддоны**.
1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного аддона и выберите пункт **Редактировать**.
1. Внесите нужные изменения в код настройки аддона.
1. Нажмите кнопку **Изменить настройки**.
1. В открывшемся окне подтвердите выполнение операции.

</tabpanel>
</tabs>

Если редактирование завершилось с ошибкой:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. В общем списке [установленных аддонов](#k8s-manage-addons-installed) нажмите кнопку **Повторить редактирование**.
1. Выберите один из вариантов устранения неисправности:

   - **Восстановить**: внести изменения в последние настройки аддона.
   - **Сбросить**: сбросить параметры аддона до последнего рабочего состояния.

1. В открывшемся окне внесите нужные изменения в настройки аддона.
1. Нажмите кнопку **Изменить настройки**.
1. В открывшемся окне подтвердите выполнение операции.

</tabpanel>
</tabs>

## Обновление версии аддона {params[number=1.4;position=prefix;anchor=k8s-manage-addons-update]}

Доступно только увеличение версии аддона. Для обновления некоторых аддонов предварительно необходимо удалить предыдущую версию.

Не все аддоны можно обновить с помощью интерфейсов VK Cloud. Аддон [Kube Prometheus Stack](../../../concepts/addons-and-settings/addons#k8s-addons) можно [обновить](../../../how-to-guides/update-monitoring-addon#k8s-update-monitoring-addon) только вручную.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://mcs.mail.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
1. Нажмите на имя нужного кластера.
1. Перейдите на вкладку **Аддоны**.
1. Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного аддона и выберите пункт **Обновить**.
1. В открывшемся окне ознакомьтесь с изменениями.
1. (Опционально) [Обновите](../../update#k8s-update) версию кластера для совместимости с аддоном.
1. Внесите нужные изменения в настройки аддона.
1. Нажмите кнопку **Обновить**.

</tabpanel>
</tabs>

Если обновление завершилось с ошибкой:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. В общем списке [установленных аддонов](#k8s-manage-addons-installed) нажмите кнопку **Повторить обновление**.
1. Выберите один из вариантов устранения неисправности:

   - **Восстановить**: внести изменения в последние настройки обновления аддона.
   - **Сбросить**: сбросить параметры обновления аддона до последнего рабочего состояния.

1. В открывшемся окне внесите нужные изменения в настройки аддона.
1. Нажмите кнопку **Обновить**.

</tabpanel>
</tabs>

## Удаление аддона {params[number=1.5;position=prefix;anchor=k8s-manage-addons-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько аддонов, выбрав их с помощью флажков.

Чтобы удалить аддон:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
1. Нажмите на имя нужного кластера.
1. Перейдите на вкладку **Аддоны**.
1. Если вы хотите удалить аддон External Secrets Operator или Velero, выполните предварительные шаги:

   <tabs>
   <tablist>
   <tab>External Secrets Operator</tab>
   <tab>Velero</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Подключитесь](../../../connect/kubectl#k8s-kubectl) к кластеру с помощью `kubectl`.
   1. Удалите все созданные экземпляры ресурсов, относящиеся к Custom Resource Definitions (CRD) аддона, из всех пространств имен:

      ```console
      kubectl -n <ПРОСТРАНСТВО_ИМЕН> delete <ТИП_РЕСУРСА> <ИМЯ_ЭКЗЕМПЛЯРА>
      ```

      Здесь:

      - `<ПРОСТРАНСТВО_ИМЕН>` — пространство имен, в котором находится созданный экземпляр ресурса.
      - `<ТИП_РЕСУРСА>` — тип ресурса, созданный для аддона. Примеры: `ExternalSecret`, `SecretStore`, `ClusterSecretStore`.
      - `<ИМЯ_ЭКЗЕМПЛЯРА>` — имя экземпляра, который вы хотите удалить.

      Подробнее в официальной документации [External Secrets Operator](https://external-secrets.io/v2.5.0/introduction/getting-started/#uninstalling).

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. [Подключитесь](../../../connect/kubectl#k8s-kubectl) к кластеру с помощью `kubectl`.
    1. Удалите все созданные экземпляры ресурсов, относящиеся к Custom Resource Definitions (CRD) аддона, из всех пространств имен:

       ```console
       kubectl -n <ПРОСТРАНСТВО_ИМЕН> delete <ТИП_РЕСУРСА> <ИМЯ_ЭКЗЕМПЛЯРА>
       ```

       Здесь:

        - `<ПРОСТРАНСТВО_ИМЕН>` — пространство имен, в котором находится созданный экземпляр ресурса.
        - `<ТИП_РЕСУРСА>` — тип ресурса, созданный для аддона. Примеры: `Backup`, `Schedule`, `Restore`.
        - `<ИМЯ_ЭКЗЕМПЛЯРА>` — имя экземпляра, который вы хотите удалить.

       Подробнее в [официальной документации Velero](https://velero.io/docs/main/uninstalling/).

   
   
   </tabpanel>
   </tabs>

1. Выполните одно из действий для нужного аддона:

   - Выберите с помощью флажка аддон, затем нажмите кнопку **Удалить**.
   - Нажмите ![](../../../../../assets/more-icon.svg "inline") для нужного аддона и выберите пункт **Удалить аддон**.

1. Подтвердите удаление.

</tabpanel>
<tabpanel>



1. [Установите Terraform и настройте окружение](../../../../../tools-for-using-services/terraform/quick-start), если это еще не сделано.
1. В файле конфигурации Terraform удалите или закомментируйте блок с удаляемыми аддонами.
1. Ознакомьтесь с планируемыми изменениями:

   ```console
   terraform plan
   ```

1. Примените изменения:

   ```console
   terraform apply
   ```

</tabpanel>
</tabs>

<warn>


Постоянные тома (PV), созданные для аддона, не удаляются автоматически, так как на них могут оставаться нужные данные. При необходимости удалите их самостоятельно с помощью [политики освобождения томов](../../../concepts/storage#k8s-storage-reclaim-policies).

</warn>
