# Управление правилами доступа {params[number=1;position=prefix;anchor=iaas-fs-access-rules]}

## Добавление правила доступа {params[number=1.1;position=prefix;anchor=iaas-fs-access-rules-adding]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**.
1. Нажмите на имя нужного файлового хранилища.
1. Перейдите на вкладку **Правила доступа**.
1. Нажмите **Добавить новое правило**.
1. Укажите IP или адрес подсети источника и режим доступа.
1. Нажмите **Добавить правило**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Добавьте правило доступа с помощью команды:

   ```console
   openstack share access create <ХРАНИЛИЩЕ> ip <IP_СЕТИ> --access-level <РЕЖИМ_ДОСТУПА>
   ```

   Здесь:

   - `<ХРАНИЛИЩЕ>` — имя или идентификатор файлового хранилища.
   - `<IP_СЕТИ>` — адрес сети файлового хранилища в формате CIDR.
   - `<РЕЖИМ_ДОСТУПА>` — аргумент, который принимает значения `rw` (чтение и запись) или `ro` (только чтение).

1. Проверьте, что правило создано успешно, запросив список правил доступа:

   ```console
   openstack share access list <ХРАНИЛИЩЕ>
   ```

   Здесь `<ХРАНИЛИЩЕ>` — имя или идентификатор файлового хранилища.

</tabpanel>
</tabs>

## Удаление правила доступа {params[number=1.2;position=prefix;anchor=iaas-fs-access-rules-deleting]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужное файловое хранилище.
1. Перейдите в раздел **Облачные вычисления** → **Файловое хранилище**.
1. Нажмите на имя нужного файлового хранилища.
1. Перейдите на вкладку **Правила доступа**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного правила и выберите пункт **Удалить**.
1. Нажмите **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Убедитесь, что клиент Manila [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. Получите идентификатор нужного правила, запросив список правил доступа:

   ```console
   openstack share access list <ХРАНИЛИЩЕ>
   ```

   Здесь `<ХРАНИЛИЩЕ>` — имя или идентификатор файлового хранилища.

1. Удалите правило доступа с помощью команды:

   ```console
   openstack share access delete <ХРАНИЛИЩЕ> <ID_ПРАВИЛА>
   ```

   Здесь:

   - `<ХРАНИЛИЩЕ>` — имя или идентификатор файлового хранилища.
   - `<ID_ПРАВИЛА>` — идентификатор правила доступа, которое нужно удалить.

</tabpanel>
</tabs>
