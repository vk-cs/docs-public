# Argo CD {params[number=1;position=prefix;anchor=mk8s-install-advanced-argo-cd]}

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-argo-cd-prep]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Установка аддона {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-argo-cd-install]}

Для аддона [Argo CD](../../../../concepts/addons-and-settings/addons#mk8s-addons-argo-cd) доступно [несколько вариантов установки](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features).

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
    1. Нажмите кнопку **Установить** на карточке аддона `argocd` и нажмите кнопку **Установить аддон**.
    1. (Опционально) Отредактируйте:

        - выбранную версию;
        - название приложения;
        - название пространства имен, куда будет установлен аддон;
        - [код настройки аддона](#mk8s-install-advanced-argo-cd-edit-code).

          <warn>

          
          Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
          

          </warn>

    1. Нажмите кнопку **Установить аддон**.

       Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>


1. Изучите [официальную документацию Argo CD](https://argo-cd.readthedocs.io/en/stable/), чтобы избежать ошибок при настройке аддона и работе с ним. В частности, при работе с аддоном вам понадобится:

   - получить доступ к веб-интерфейсу Argo CD;
   - подключить Git-репозиторий с конфигурацией кластера;
   - запустить ручную или автоматическую синхронизацию состояния кластера с Git-репозиторием.
1. (Опционально) [Познакомьтесь с практическим руководством по работе с Argo CD](../../../../how-to-guides/argo-cd#mk8s-argo-cd).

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
    1. Нажмите кнопку **Установить** на карточке аддона `argocd` и нажмите кнопку **Установить аддон**.
    1. (Опционально) Отредактируйте:

        - выбранную версию;
        - название приложения;
        - название пространства имен, куда будет установлен аддон;
        - [код настройки аддона](#mk8s-install-advanced-argo-cd-edit-code).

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
   </tabs>


1. Изучите [официальную документацию Argo CD](https://argo-cd.readthedocs.io/en/stable/), чтобы избежать ошибок при настройке аддона и работе с ним. В частности, при работе с аддоном вам понадобится:

   - получить доступ к веб-интерфейсу Argo CD;
   - подключить Git-репозиторий с конфигурацией кластера;
   - запустить ручную или автоматическую синхронизацию состояния кластера с Git-репозиторием.
1. (Опционально) [Познакомьтесь с практическим руководством по работе с Argo CD](../../../../how-to-guides/argo-cd#mk8s-argo-cd).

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
    1. Нажмите кнопку **Установить** на карточке аддона `argocd` и нажмите кнопку **Установить аддон**.
    1. (Опционально) Отредактируйте:

        - выбранную версию;
        - название приложения;
        - название пространства имен, куда будет установлен аддон.

    1. Нажмите кнопку **Установить аддон**.

       Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>


1. Изучите [официальную документацию Argo CD](https://argo-cd.readthedocs.io/en/stable/), чтобы избежать ошибок при настройке аддона и работе с ним. В частности, при работе с аддоном вам понадобится:

   - получить доступ к веб-интерфейсу Argo CD;
   - подключить Git-репозиторий с конфигурацией кластера;
   - запустить ручную или автоматическую синхронизацию состояния кластера с Git-репозиторием.
1. (Опционально) [Познакомьтесь с практическим руководством по работе с Argo CD](../../../../how-to-guides/argo-cd#mk8s-argo-cd).

</tabpanel>
</tabs>

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-argo-cd-edit-code]}

Редактирование кода аддона применимо для стандартной установки и установки на выделенные worker-узлы.

Полный код настройки аддона вместе с описанием полей доступен на [GitHub](https://github.com/argoproj/argo-helm/blob/main/charts/argo-cd/values.yaml).

После редактирования кода продолжите установку аддона.