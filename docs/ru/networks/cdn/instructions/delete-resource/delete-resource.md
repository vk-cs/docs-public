# Удаление CDN-ресурса {params[number=1;position=prefix;anchor=cdn-delete-resource]}

Вы можете удалить CDN-ресурс двумя способами:

- [Через интерфейс сервиса CDN](#cdn-delete-resource-cdn-interface).

- [Через интерфейс бакета](#cdn-delete-resource-bucket-interface) в сервисе [VK Object Storage](/ru/storage/s3).

  Этот способ применим, если CDN-ресурс [был создан через интерфейс бакета](../../../../networks/cdn/instructions/create-resource#cdn-create-resource-bucket-ui).

## Удаление через интерфейс сервиса CDN {params[number=1.1;position=prefix;anchor=cdn-delete-resource-cdn-interface]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько CDN-ресурсов, выбрав их с помощью флажков.

Для удаления CDN-ресурса:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный CDN-ресурс.
1. Перейдите в раздел **CDN → CDN-ресурсы**.
1. Выполните одно из действий для нужного CDN-ресурса:

   - Выберите с помощью флажка ресурс, затем нажмите кнопку **Удалить**.
   - Нажмите ![ ](../../../../assets/more-icon.svg "inline") для ресурса и выберите пункт **Удалить**.

1. Подтвердите удаление.

</tabpanel>
</tabs>

## Удаление через интерфейс бакета {params[number=1.2;position=prefix;anchor=cdn-delete-resource-bucket-interface]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Объектное хранилище → Бакеты**.
1. Нажмите на имя нужного бакета.
1. Перейдите на вкладку **CDN**.
1. Выключите опцию **Использовать CDN для данного бакета**.
1. Нажмите кнопку **Сохранить изменения**.
1. В появившемся окне выберите опцию **Удалить привязанный CDN-ресурс**.
1. Нажмите кнопку **Отключить CDN**.

</tabpanel>
</tabs>
