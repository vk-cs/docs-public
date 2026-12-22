# Работа со снимками {params[number=1;position=prefix;anchor=iaas-fs-snapshots]}

## Создание снимка {params[number=1.1;position=prefix;anchor=iaas-fs-snapshots-creating]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного хранилища и выберите пункт **Создать снимок**.
1. (Опционально) Измените название снимка и добавьте описание.
1. Нажмите **Создать снимок**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Выполните команду:

   ```console
   openstack share snapshot create --name <ИМЯ_СНИМКА> <ХРАНИЛИЩЕ>
   ```
   Здесь:

   - `<ИМЯ_СНИМКА>` — имя для создаваемого снимка файлового хранилища.
   - `<ХРАНИЛИЩЕ>` — имя или идентификатор файлового хранилища.

</tabpanel>
</tabs>

## Получение списка снимков {params[number=1.2;position=prefix;anchor=iaas-fs-snapshots-getting]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного хранилища и выберите пункт **Список снимков**. Отобразится информация о снимках.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Выполните команду:

   ```console
   openstack share snapshot list --share <ХРАНИЛИЩЕ>
   ```

   Здесь `<ХРАНИЛИЩЕ>` — имя или идентификатор файлового хранилища.

</tabpanel>
</tabs>

## Восстановление хранилища из снимка {params[number=1.3;position=prefix;anchor=iaas-fs-snapshots-restoring]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного хранилища и выберите пункт **Список снимков**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного снимка и выберите пункт **Восстановить файловое хранилище**.
1. Нажмите **Подтвердить**. Начнется процесс создания нового хранилища из снимка.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Выполните команду:

   ```console
   openstack share create --snapshot-id <ID_СНИМКА> --share-type <ТИП_ХРАНИЛИЩА> --name <ИМЯ_ХРАНИЛИЩА> <ПРОТОКОЛ> <РАЗМЕР>
   ```

   Здесь:

   - `<ID_СНИМКА>` — идентификатор снимка, на основе которого будет создано новое файловое хранилище.
   - `<ТИП_ХРАНИЛИЩА>` — тип создаваемого файлового хранилища.
   - `<ИМЯ_ХРАНИЛИЩА>` — имя для создаваемого файлового хранилища.
   - `<ПРОТОКОЛ>` — протокол для доступа к хранилищу из операционной системы: CIFS или NFS.
   - `<РАЗМЕР>` — размер файлового хранилища в ГБ.

   Значения `<ТИП_ХРАНИЛИЩА>`, `<ПРОТОКОЛ>` и `<РАЗМЕР>` должны совпадать с соответствующими характеристиками снимка.

</tabpanel>
</tabs>

## Удаление снимка {params[number=1.4;position=prefix;anchor=iaas-fs-snapshots-deleting]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного хранилища и выберите пункт **Список снимков**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного снимка и выберите пункт **Удалить снимок**.
1. Нажмите **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Выполните команду:

   ```console
   openstack share snapshot delete <СНИМОК>
   ```

   Здесь `<СНИМОК>` — имя или идентификатор снимка, который нужно удалить.

</tabpanel>
</tabs>
