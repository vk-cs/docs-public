# Ключи доступа к бакету {params[number=1;position=prefix;anchor=s3-instructions-bucket-keys]}

Чтобы предоставить кому-либо доступ к объектам в бакете, добавьте в него [ключи доступа](../../../concepts/access/account-and-keys#s3-concepts-account-and-keys-bucket-access-keys). Ключи, привязанные к бакету, предоставляют доступ ко всему бакету или к объектам в нем, которые имеют общий [префикс](../../../concepts/about#s3-concepts-about-object-key).

## Добавление ключей доступа {params[number=1.1;position=prefix;anchor=s3-instructions-bucket-keys-add]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя нужного бакета.
1. Перейдите на вкладку **Ключи** и нажмите кнопку **Добавить ключ**.
1. Введите имя ключа. Требования к имени:

   - содержит от 4 до 74 символов;
   - начинается и заканчивается буквой или цифрой;
   - состоит только из строчных латинских букв, цифр и символов: `.`, `-`, `_`;
   - уникально в рамках всей платформы VK Cloud во всех регионах.

1. Включите опцию **Ограничить доступ**, если нужно предоставить доступ только к некоторым объектам бакета. Если опция выключена, созданный ключ предоставит доступ ко всем объектам бакета.
1. Введите префикс объектов — доступ будет предоставлен только к тем объектам, имя которых содержит указанный префикс. Если вы указали префикс, которого еще нет в бакете, будет добавлена пустая директория с именем префикса.
1. Нажмите кнопку **Создать**.
1. Откроется окно, которое содержит идентификатор ключа (**Access Key ID**) и секретный ключ (**Secret Key**). Скопируйте значение поля **Secret Key** и сохраните его на своем устройстве.

<warn>


После закрытия окна восстановить секретный ключ будет невозможно. Если ключ утерян, создайте новый.

</warn>

</tabpanel>
<tabpanel>



Воспользуйтесь методом `CreatePrefixKey` [REST API сервиса](../../../api/pak#api-spec-s3-pak-create).

</tabpanel>
</tabs>

## Просмотр ключей доступа {params[number=1.2;position=prefix;anchor=s3-instructions-bucket-keys-view]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. Выберите проект, в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя нужного бакета и перейдите на вкладку **Ключи**.

На вкладке **Ключи** отображается список ключей доступа, добавленных в бакет.

</tabpanel>
<tabpanel>



Воспользуйтесь методом `ListPrefixKeys` [REST API сервиса](../../../api/pak#api-spec-s3-pak-list).

</tabpanel>
</tabs>

## Удаление ключей доступа {params[number=1.3;position=prefix;anchor=s3-instructions-bucket-keys-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько ключей, выбрав их с помощью флажков.


1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя нужного бакета и перейдите на вкладку **Ключи**.
1. Удалите ключ одним из способов:

   - Нажмите на значок ![trash-icon](../../../assets/trash-icon.svg "inline") напротив ключа, который нужно удалить.
   - Выберите ключ с помощью флажка, затем нажмите кнопку ![trash-icon](../../../assets/trash-icon.svg "inline") **Удалить**.

1. Подтвердите удаление.

</tabpanel>
<tabpanel>



Воспользуйтесь методом `DeletePrefixKey` [REST API сервиса](../../../api/pak#api-spec-s3-pak-delete).

</tabpanel>
</tabs>
