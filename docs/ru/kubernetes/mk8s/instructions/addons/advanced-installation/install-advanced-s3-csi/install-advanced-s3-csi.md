# Container Storage Interface для S3 (S3-CSI) {params[number=1;position=prefix;anchor=mk8s-install-advanced-s3-csi]}

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-s3-csi-prep]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).
1. [Создайте](../../../../../../storage/s3/instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key) аккаунт VK Object Storage и сохраните на своем устройстве идентификатор ключа (**Access Key ID**) и секретный ключ (**Secret Key**). Используйте эти значения при установке аддона, чтобы у него был доступ к нужному хранилищу VK Object Storage.

   Если вы хотите использовать другое S3-совместимое хранилище, получите для него аналогичные данные авторизации у вашего поставщика.

## Установка аддона {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-s3-csi-install]}

Для аддона [S3-CSI](../../../../concepts/addons-and-settings/addons#mk8s-addons-s3) доступно [несколько вариантов установки](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features).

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
   </tablist>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
   1. Нажмите на имя нужного кластера.
   1. Перейдите на вкладку **Аддоны**.
   1. Нажмите кнопку **Установить** на карточке аддона `s3-csi` и нажмите кнопку **Установить аддон**.

   
   1. При необходимости отредактируйте:
   
      - выбранную версию;
      - название приложения;
      - название пространства имен, куда будет установлен аддон.
   
   1. Настройте код аддона для работы с S3-совместимым хранилищем. Для этого добавьте в блок `secret` нужные значения:
      
      ```console
      secret:
       ...
       # S3 Access Key ID
       accessKey: "<ACCESS_KEY_ID>"
       # S3 Secret Key
       secretKey: "<SECRET_KEY>"
       # The endpoint of the S3 service to be used. You can provide a custom S3 endpoint address.
       # Defaults to the VK Object Storage URL.
       endpoint: "{{ <URL_ХРАНИЛИЩА> }}"
       # The S3 service region to be used.
       region: "<РЕГИОН>"
      ```
      Здесь: 
      
      - `<ACCESS_KEY_ID>` и `<SECRET_KEY>` — значения, полученные при создании аккаунта VK Object Storage.
      - `<URL_ХРАНИЛИЩА>` — эндпоинт S3-совместимого API хранилища. Если вы используете VK Object Storage, это параметр указывать не нужно, так как он задан по умолчанию. 
      - `<РЕГИОН>` — регион объектного хранилища. Если вы используете VK Object Storage, этот параметр также указывать не нужно. Для других объектных хранилищ уточняйте, обязателен ли этот параметр, в официальной документации поставщика.
   
   1. При необходимости [внесите](#k8s-install-advanced-s3-csi-edit-code) дополнительные изменения в код настройки аддона.
   
      <warn>

      
      Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
      

      </warn>

   1. Нажмите кнопку **Установить аддон**.

      Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>

1. (Опционально) [Познакомьтесь с официальной документацией аддона](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/README.md).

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

      Если такой группы нет — [добавьте ее](../../../manage-node-group#mk8s-manage-node-group-add-group).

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
   1. Нажмите кнопку **Установить** на карточке аддона `s3-csi` и нажмите кнопку **Установить аддон**.

   
   1. При необходимости отредактируйте:
   
      - выбранную версию;
      - название приложения;
      - название пространства имен, куда будет установлен аддон.
   
   1. Настройте код аддона для работы с S3-совместимым хранилищем. Для этого добавьте в блок `secret` нужные значения:
      
      ```console
      secret:
       ...
       # S3 Access Key ID
       accessKey: "<ACCESS_KEY_ID>"
       # S3 Secret Key
       secretKey: "<SECRET_KEY>"
       # The endpoint of the S3 service to be used. You can provide a custom S3 endpoint address.
       # Defaults to the VK Object Storage URL.
       endpoint: "{{ <URL_ХРАНИЛИЩА> }}"
       # The S3 service region to be used.
       region: "<РЕГИОН>"
      ```
      Здесь: 
      
      - `<ACCESS_KEY_ID>` и `<SECRET_KEY>` — значения, полученные при создании аккаунта VK Object Storage.
      - `<URL_ХРАНИЛИЩА>` — эндпоинт S3-совместимого API хранилища. Если вы используете VK Object Storage, это параметр указывать не нужно, так как он задан по умолчанию. 
      - `<РЕГИОН>` — регион объектного хранилища. Если вы используете VK Object Storage, этот параметр также указывать не нужно. Для других объектных хранилищ уточняйте, обязателен ли этот параметр, в официальной документации поставщика.
   
   1. При необходимости [внесите](#k8s-install-advanced-s3-csi-edit-code) дополнительные изменения в код настройки аддона.
   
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

1. (Опционально) [Познакомьтесь с официальной документацией аддона](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/README.md).

</tabpanel>
<tabpanel>



<info>


При быстрой установке код настройки аддона не редактируется.

Если это вам не подходит, выполните **стандартную установку** или **установку на выделенные worker-узлы**.

</info>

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
   1. Нажмите кнопку **Установить** на карточке аддона `s3-csi` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - выбранную версию;
      - название приложения;
      - название пространства имен, куда будет установлен аддон.

   1. Нажмите кнопку **Установить аддон**.

      Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>

1. (Опционально) [Познакомьтесь с официальной документацией аддона](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/README.md).

</tabpanel>
</tabs>

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-s3-csi-edit-code]}

Редактирование кода аддона применимо для стандартной установки и установки на выделенные worker-узлы.

Полный код настройки аддона вместе с описанием полей доступен на [GitHub](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/deploy/helm/csi-s3/values.yaml).

После редактирования кода продолжите установку аддона.