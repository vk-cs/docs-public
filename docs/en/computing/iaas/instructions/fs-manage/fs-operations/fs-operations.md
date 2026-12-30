# Managing file storage {params[number=1;position=prefix;anchor=iaas-fs-operations]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Viewing the list of file storages {params[number=1.1;position=prefix;anchor=iaas-fs-operations-list-view]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Выберите [проект](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**. Отобразится список файловых хранилищ.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Выполните команду:

   ```console
   openstack share list
   ```

</tabpanel>
</tabs>

## Viewing file storage information {params[number=1.2;position=prefix;anchor=iaas-fs-operations-info-view]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Выберите [проект](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**.
1. Нажмите на имя нужного файлового хранилища. Отобразится информация о нем.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Выполните команду:

   ```console
   openstack share show <ХРАНИЛИЩЕ>
   ```

   Здесь `<ХРАНИЛИЩЕ>` — имя или идентификатор файлового хранилища.

</tabpanel>
</tabs>

## Increasing file storage size {params[number=1.3;position=prefix;anchor=iaas-fs-operations-size]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Выберите [проект](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного хранилища и выберите пункт **Изменить размер**.
1. Введите значение и нажмите **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Выполните команду:

   ```console
   openstack share extend <ХРАНИЛИЩЕ> <РАЗМЕР>
   ```

   Здесь:

   - `<ХРАНИЛИЩЕ>` — имя или идентификатор файлового хранилища.
   - `<РАЗМЕР>` — новый размер файлового хранилища в ГБ.

</tabpanel>
</tabs>

<info>


Размер файлового хранилища нельзя уменьшить.

</info>

## Deleting a file storage and its network {params[number=1.4;position=prefix;anchor=iaas-fs-operations-delete]}

Для удаления файлового хранилища необходимо сначала [демонтировать](../../../../../computing/iaas/instructions/fs-manage/fs-connect#iaas-fs-connect-unmount) его на виртуальных машинах и [удалить](../../../../../computing/iaas/instructions/fs-manage/fs-snapshots#iaas-fs-snapshots-deleting) все его снимки.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Выберите [проект](../../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного хранилища и выберите пункт **Удалить**.
1. Нажмите **Подтвердить**.

Одновременно с файловым хранилищем будет удалена созданная для него сеть.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Чтобы удалить файловое хранилище, выполните команду:

   ```console
   openstack share delete <ХРАНИЛИЩЕ>
   ```

   Здесь `<ХРАНИЛИЩЕ>` — имя или идентификатор файлового хранилища, которое нужно удалить.

1. Чтобы удалить сеть файлового хранилища, выполните команду:

   ```console
   openstack share network delete <ID_СЕТИ>
   ```

   Здесь `<ID_СЕТИ>` — идентификатор сети файлового хранилища, которую нужно удалить.

</tabpanel>
</tabs>