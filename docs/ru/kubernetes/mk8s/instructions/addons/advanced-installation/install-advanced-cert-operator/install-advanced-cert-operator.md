# Cert-operator {params[number=1;position=prefix;anchor=mk8s-install-advanced-cert-operator]}

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-cert-operator-prep]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Установка аддона {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-cert-operator-install]}

Аддон [cert-operator](../../../../concepts/addons-and-settings/addons#mk8s-addons-cert-operator) запускает по одному поду на каждом worker-узле кластера и синхронизирует на них CA-сертификаты. Доступны [стандартная и быстрая установка](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features).

<tabs>
<tablist>
<tab>Стандартная установка</tab>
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
    1. Выберите проект, где находится нужный кластер.
    1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
    1. Нажмите на имя нужного кластера.
    1. Перейдите на вкладку **Аддоны**.
    1. Нажмите кнопку **Установить** на карточке аддона `cert-operator` и нажмите кнопку **Установить аддон**.
    1. (Опционально) Отредактируйте:

        - выбранную версию;
        - название приложения;
        - название пространства имен, куда будет установлен аддон (по умолчанию `cert-operator`);
        - [код настройки аддона](#mk8s-install-advanced-cert-operator-edit-code).

          <warn>

          
          Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
          

          </warn>

    1. Нажмите кнопку **Установить аддон**.

       Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>

1. (Опционально) [Познакомьтесь с практическим руководством по работе с cert-operator](../../../../how-to-guides/cert-operator#mk8s-cert-operator).

</tabpanel>
<tabpanel>



<info>


При быстрой установке код настройки аддона не редактируется.

</info>

1. Установите аддон:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
    1. Выберите проект, где находится нужный кластер.
    1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
    1. Нажмите на имя нужного кластера.
    1. Перейдите на вкладку **Аддоны**.
    1. Нажмите кнопку **Установить** на карточке аддона `cert-operator` и нажмите кнопку **Установить аддон**.
    1. (Опционально) Отредактируйте:

        - выбранную версию;
        - название приложения;
        - название пространства имен, куда будет установлен аддон (по умолчанию `cert-operator`).

    1. Нажмите кнопку **Установить аддон**.

       Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>

1. (Опционально) [Познакомьтесь с практическим руководством по работе с cert-operator](../../../../how-to-guides/cert-operator#mk8s-cert-operator).

</tabpanel>
</tabs>

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-cert-operator-edit-code]}

Редактирование кода аддона применимо только для стандартной установки.

В коде можно изменить параметр `reconcileInterval` — интервал, с которым аддон синхронизирует CA-сертификаты на worker-узлах кластера. По умолчанию его значение `30s`.

Остальные параметры подов аддона (`tolerations`, `nodeSelector`, `affinity`, `priorityClassName` и другие) задаются стандартным образом, как для других ресурсов Kubernetes. С помощью `nodeSelector`, `affinity` или `tolerations` можно ограничить список узлов, на которых аддон синхронизирует CA-сертификаты.

После редактирования кода продолжите установку аддона.
