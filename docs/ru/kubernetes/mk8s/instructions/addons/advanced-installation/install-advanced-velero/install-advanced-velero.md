# Velero {params[number=1;position=prefix;anchor=mk8s-install-advanced-velero]}

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-velero-prep]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

1. Подготовьте хранилище в сервисе [VK Object Storage](../../../../../../storage/s3/concepts/about#s3-concepts-about), где будут храниться резервные копии, которые создает Velero. Для этого:
   1. [Создайте бакет](../../../../../../storage/s3/instructions/buckets/create-bucket#s3-instructions-create-bucket) с классом хранения `Hotbox`.
   1. [Создайте аккаунт](../../../../../../storage/s3/instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key) в VK Object Storage и сохраните на своем устройстве идентификатор ключа (**Access Key ID**) и секретный ключ (**Secret Key**). 
   
   Используйте эти данные при установке аддона.

## Установка аддона {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-velero-install]}

Для аддона [Velero](../../../../concepts/addons-and-settings/addons#mk8s-addons-velero) доступно [несколько вариантов установки](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features).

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
   </tablist>
   <tabpanel>
   
   

    1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
    1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
    1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
    1. Нажмите на имя нужного кластера.
    1. Перейдите на вкладку **Аддоны**.
    1. Нажмите кнопку **Установить** на карточке аддона `velero` и нажмите кнопку **Установить аддон**.

   
   
   1. При необходимости отредактируйте:
   
      - выбранную версию;
      - название приложения;
      - название пространства имен, куда будет установлен аддон.
          
   1. Настройте код аддона, чтобы хранить создаваемые резервные копии в VK Object Storage. Для этого добавьте следующие параметры:
   
      <table class="tableblock frame-all grid-all stretch">
      <colgroup>
      <col style="width: 50%;">
      <col style="width: 50%;">
      </colgroup>
      <thead>
      <tr>
      <th class="tableblock halign-left valign-top">Параметр</th>
      <th class="tableblock halign-left valign-top">Значение
      </th>
      </tr>
      </thead>
      <tbody>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`bucket`, блок `configuration`</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">Имя созданного бакета
      </p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_access_key_id`, блок `credentials`</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор ключа (`Access Key ID`) аккаунта VK Object Storage
      </p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_secret_access_key`, блок `credentials`</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">Секретный ключ (`Secret Key`) аккаунта VK Object Storage</p></td>
      </tr>
      </tbody>
      </table>
      
   1. При необходимости [внесите](#k8s-install-advanced-velero-edit-code) дополнительные изменения в код настройки аддона.
   
      <warn>

      
      Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
      

      </warn>
   
   
   

    1. Нажмите кнопку **Установить аддон**.

       Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>




1. Убедитесь, что аддон установлен с корректными настройками хранилища VK Object Storage:

   1. [Подключитесь](../../../../connect/kubectl#k8s-kubectl) к кластеру с помощью `kubectl`.
   1. Убедитесь, что под, на котором расположен Velero, запущен, с помощью команды:
      
      ```console
      kubectl -n velero get pods 
      ```
   
      В выводе команды статус пода должен быть `Running`.
   
   1. Убедитесь, что указанное хранилище VK Object Storage доступно для Velero, с помощью команды:
      
      ```console
      kubectl -n velero get backupstoragelocations 
      ```
      
      В выводе команды состояние конфигурации, которое отображается в столбце `PHASE`, должно быть `Available`.

1. (Опционально) [Познакомьтесь с официальной документацией Velero](https://velero.io/docs/main/).
1. (Опционально) [Познакомьтесь с практическими руководствами по работе с Velero](../../../../how-to-guides/managed-velero#k8s-how-to-velero-managed).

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

       Если такой группы нет, [добавьте ее](../../../manage-node-group#mk8s-manage-node-group-add-group).

    1. [Задайте](../../../manage-node-group#mk8s-manage-node-group-labels-taints) для этой группы узлов, если это еще не сделано:

        - Метку (label): ключ `addonNodes`, значение `dedicated`.
        - Ограничение (taint): эффект `NoSchedule`, ключ `addonNodes`, значение `dedicated`.

   
   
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
    1. Нажмите кнопку **Установить** на карточке аддона `velero` и нажмите кнопку **Установить аддон**.

    
    
    1. При необходимости отредактируйте:
    
       - выбранную версию;
       - название приложения;
       - название пространства имен, куда будет установлен аддон.
           
    1. Настройте код аддона, чтобы хранить создаваемые резервные копии в VK Object Storage. Для этого добавьте следующие параметры:
    
       <table class="tableblock frame-all grid-all stretch">
       <colgroup>
       <col style="width: 50%;">
       <col style="width: 50%;">
       </colgroup>
       <thead>
       <tr>
       <th class="tableblock halign-left valign-top">Параметр</th>
       <th class="tableblock halign-left valign-top">Значение</th>
       </tr>
       </thead>
       <tbody>
       <tr>
       <td class="tableblock halign-left valign-top"><p class="tableblock">`bucket`, блок `configuration`</p></td>
       <td class="tableblock halign-left valign-top"><p class="tableblock">Имя созданного бакета</p></td>
       </tr>
       <tr>
       <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_access_key_id`, блок `credentials`</p></td>
       <td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор ключа (`Access Key ID`) аккаунта VK Object Storage</p></td>
       </tr>
       <tr>
       <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_secret_access_key`, блок `credentials`</p></td>
       <td class="tableblock halign-left valign-top"><p class="tableblock">Секретный ключ (`Secret Key`) аккаунта VK Object Storage</p></td>
       </tr>
       </tbody>
       </table>
       
    1. При необходимости [внесите](#k8s-install-advanced-velero-edit-code) дополнительные изменения в код настройки аддона.
    
       <warn>

       
       Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
       

       </warn>
    
    
    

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

    1. Нажмите кнопку **Установить аддон**.

       Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>




1. Убедитесь, что аддон установлен с корректными настройками хранилища VK Object Storage:

   1. [Подключитесь](../../../../connect/kubectl#k8s-kubectl) к кластеру с помощью `kubectl`.
   1. Убедитесь, что под, на котором расположен Velero, запущен, с помощью команды:
      
      ```console
      kubectl -n velero get pods 
      ```
   
      В выводе команды статус пода должен быть `Running`.
   
   1. Убедитесь, что указанное хранилище VK Object Storage доступно для Velero, с помощью команды:
      
      ```console
      kubectl -n velero get backupstoragelocations 
      ```
      
      В выводе команды состояние конфигурации, которое отображается в столбце `PHASE`, должно быть `Available`.

1. (Опционально) [Познакомьтесь с официальной документацией Velero](https://velero.io/docs/main/).
1. (Опционально) [Познакомьтесь с практическими руководствами по работе с Velero](../../../../how-to-guides/managed-velero#k8s-how-to-velero-managed).

</tabpanel>
</tabs>

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-velero-edit-code]}

Редактирование кода аддона применимо для стандартной установки и установки на выделенные worker-узлы.

Полный код настройки аддона вместе с описанием полей доступен на [GitHub](https://github.com/vmware-tanzu/helm-charts/blob/velero-12.1.0/charts/velero/values.yaml).

После редактирования кода продолжите установку аддона.