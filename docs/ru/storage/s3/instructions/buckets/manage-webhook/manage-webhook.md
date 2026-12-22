# Управление вебхуками {params[number=1;position=prefix;anchor=s3-instructions-manage-webhook]}

VK Object Storage позволяет настроить уведомления о добавлении или удалении объекта из бакета.

<info>


Обычно уведомления доставляются за секунды, но иногда это может занять минуту или больше.

</info>

## Добавление вебхука {params[number=1.1;position=prefix;anchor=s3-instructions-manage-webhook-add]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.

1. Перейдите на вкладку **Webhooks** и нажмите кнопку ![plus-icon](../../../assets/plus-icon.svg "inline") **Добавить**.
1. Укажите параметры вебхука:

   - **ID**: имя вебхука. Имя должно быть уникальным в рамках одного бакета.
   - **Event**: события, при которых должно отправляться уведомление:

     - `ObjectCreated` — добавление объекта в бакет любым способом, включает в себя события `PutObject`, `PutObjectCopy` и `CompleteMultipartUpload`;
     - `PutObject` — добавление объекта;
     - `PutObjectCopy` — добавление копии объекта;
     - `CompleteMultipartUpload` — добавление объекта составным методом;
     - `ObjectRemoved` — удаление объекта любым способом, включает в себя событие `DeleteObject`;
     - `DeleteObject` — удаление объекта.

   - **URL**: адрес сервера приема вебхуков. Например, `http://83.166.234.90/webhook`. Для приема вебхуков на сервере должны быть настроены порты `80` или `443`.
   - **Filter prefix**: фильтр, который позволяет генерировать вебхуки на события только с теми объектами, имя которых содержит указанный префикс. Например, если ввести значение `images`, то вебхуки будут отправляться при изменении объектов типа `bucket\images\picture.png`, `bucket\images\picture.svg`. В личном кабинете префикс отображается в виде директории.
   - **Filter suffix**: фильтр, который позволяет генерировать вебхуки на события только с теми объектами, имя которых содержит указанный суффикс. Например, если ввести значение `png`, то вебхуки будут отправляться при изменении файлов с расширением `.png`.

1. Нажмите кнопку **Добавить hook**.

</tabpanel>
</tabs>

Вы можете подробно изучить механизм обмена вебхуками в VK Object Storage на [примере создания event-driven приложения](https://habr.com/ru/companies/vk/articles/510110).

## Редактирование вебхука {params[number=1.2;position=prefix;anchor=s3-instructions-manage-webhook-edit]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.

1. Перейдите на вкладку **Webhooks**.
1. Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного вебхука и выберите пункт ![pencil-icon](../../../assets/pencil-icon.svg "inline") **Редактировать hook**.
1. Отредактируйте [параметры](#s3-instructions-manage-webhook-add) вебхука.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
</tabs>

## Удаление вебхука {params[number=1.3;position=prefix;anchor=s3-instructions-manage-webhook-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить несколько вебхуков, выбрав их с помощью флажков.


1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.

1. Перейдите на вкладку **Webhooks**.
1. Удалите вебхук одним из способов:

   - Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного вебхука и выберите пункт ![trash-icon](../../../assets/trash-icon.svg "inline") **Удалить hook**.
   - Установите флажок для нужного вебхука и нажмите кнопку ![trash-icon](../../../assets/trash-icon.svg "inline") **Удалить**.

1. Подтвердите удаление.

</tabpanel>
</tabs>
