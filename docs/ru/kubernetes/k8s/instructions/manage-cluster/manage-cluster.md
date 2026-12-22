# Управление кластером {params[number=1;position=prefix;anchor=k8s-manage-cluster]}

<warn>


Через сервис Managed Containers нельзя управлять кластерами [VK Data Platform](../../../../data-platform#data-platform-main). Для этого используйте раздел VK Data Platform личного кабинета VK Cloud.

</warn>

## Запустить или остановить кластер {params[number=1.1;position=prefix;anchor=k8s-manage-cluster-start-stop]}

### Запустить кластер {params[number=1.1.1;position=prefix;anchor=k8s-manage-cluster-start]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно запустить сразу несколько остановленных кластеров, выбрав их с помощью флажков.

Для запуска кластера:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Выберите с помощью флажка нужный кластер.
1. Нажмите кнопку **Запустить**.
1. Подтвердите выполнение операции.

</tabpanel>
</tabs>

### Остановить кластер {params[number=1.1.2;position=prefix;anchor=k8s-manage-cluster-stop]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно остановить сразу несколько активных кластеров, выбрав их с помощью флажков.

Для остановки кластера:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Выберите с помощью флажка нужный кластер.
1. Нажмите кнопку **Остановить**.
1. Подтвердите выполнение операции.

</tabpanel>
</tabs>

## Получить информацию о кластере {params[number=1.2;position=prefix;anchor=k8s-manage-cluster-get-info]}

Для запущенного и остановленного кластеров доступна разная информация.
Terraform позволяет получить только часть информации о кластере.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Нажмите на имя нужного кластера. Откроется страница с информацией.

</tabpanel>
<tabpanel>




1. Убедитесь, что конфигурационный файл Terraform корректен. 

   Если параметры кластера, который управляется с помощью Terraform, были изменены через личный кабинет, эти изменения не будут отображены в конфигурационном файле. При применении этих изменений они могут быть перезаписаны или привести к неработоспособности кластера. Чтобы проверить изменения:

   1. Выполните команду:
      
      ```console
      terraform apply -refresh-only
      ```
   1. Если предложенные изменения вас устраивают, подтвердите их. 

   Подробнее в разделе [Использование Terraform](/ru/kubernetes/k8s/instructions/helpers/terraform-howto#k8s-terraform-howto-features).   
1. Выполните команду:

   ```console
   terraform state show vkcs_kubernetes_cluster.<ИМЯ_РЕСУРСА>
   ```
   Здесь `<ИМЯ_РЕСУРСА>` — имя ресурса кластера в файле конфигурации Terraform.

1. Посмотрите доступную информацию в выводе команды.

</tabpanel>
</tabs>

## Получить реквизиты для подключения к кластеру {params[number=1.3;position=prefix;anchor=k8s-manage-cluster-get-requisites]}

Доступные реквизиты:

- файл конфигурации `kubectl`;
- секрет для Kubernetes Dashboard (его можно получить только когда кластер запущен).

Операции по получению этих реквизитов подробно описаны в разделе [Подключение к кластеру](../../connect#k8s-connect).

## Изменить тип виртуальной машины для master-узлов {params[number=1.4;position=prefix;anchor=k8s-manage-cluster-change-master-type]}

Эта операция подробно описана в разделе [Масштабирование узлов кластера](../scale#k8s-instructions-scale). Ее можно выполнить, только когда кластер запущен.

## Удалить кластер {params[number=1.5;position=prefix;anchor=k8s-manage-cluster-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько кластеров, выбрав их с помощью флажков.

Для удаления кластера:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Выполните одно из действий для нужного кластера:
   - Выберите с помощью флажка кластер, затем нажмите кнопку **Удалить**.
   - Нажмите ![](../../../../assets/more-icon.svg "inline") для кластера и выберите пункт **Удалить кластер**.
1. В появившемся окне:
   1. Выберите соответствующую опцию, если необходимо удалить кластер вместе с его дисками.
   1. Нажмите кнопку **Удалить кластер**.

</tabpanel>
</tabs>