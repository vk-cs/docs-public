# Управление ключевыми парами {params[number=1;position=prefix;anchor=vk-cloud-account-manage-keypairs]}


Ключевые пары используются для [подключения к виртуальной машине по SSH](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix). Ключевая пара состоит из публичного и приватного ключей: публичный ключ размещается на ВМ, приватный — хранится у пользователя.

## Просмотр информации о ключевой паре {params[number=1.1;position=prefix;anchor=vk-cloud-account-manage-keypairs-view]}

<tabs>
<tablist>
<tab>VK Cloud Аккаунт</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://cloud.vk.ru/account) в аккаунт VK Cloud.
1. Перейдите в раздел **Ключевые пары SSH**.
1. Нажмите на имя нужной ключевой пары. Отобразится информация о ней.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../cli/openstack-cli#openstack-authorize) в проекте.
1. Выполните команду:

   ```console
   openstack keypair show <НАЗВАНИЕ_КЛЮЧЕВОЙ_ПАРЫ>
   ```

<info>


Чтобы отобразить данные только о публичном ключе, добавьте в команду опцию `--public-key`.

</info>

</tabpanel>
</tabs>

## Создание ключевой пары {params[number=1.2;position=prefix;anchor=vk-cloud-account-manage-keypairs-create]}

<tabs>
<tablist>
<tab>VK Cloud Аккаунт</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://cloud.vk.ru/account) в аккаунт VK Cloud.
1. Перейдите в раздел **Ключевые пары SSH**.
1. Нажмите кнопку **Добавить SSH ключ**.
1. Введите название ключа и нажмите кнопку **Создать ключ**.

   Приватный ключ будет загружен на локальное устройство.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../cli/openstack-cli#openstack-authorize) в проекте.
1. Выполните команду:

   ```console
   openstack keypair create
   ```

1. Сохраните приватный ключ, который отобразится на экране, в файл с расширением `.pem`.

</tabpanel>
</tabs>

## Импорт существующего ключа {params[number=1.3;position=prefix;anchor=vk-cloud-account-manage-keypairs-import]}

<tabs>
<tablist>
<tab>VK Cloud Аккаунт</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://cloud.vk.ru/account) в аккаунт VK Cloud.
1. Перейдите в раздел **Ключевые пары SSH**.
1. Нажмите кнопку **Добавить SSH ключ**.
1. Нажмите кнопку **Импортировать ключ**.
1. В открывшемся окне заполните поля:

   - **Название ключа**: укажите название создаваемой ключевой пары.
   - **Публичный ключ**: вставьте содержимое `ssh-rsa` публичного ключа.

1. Нажмите кнопку **Импортировать ключ**.

</tabpanel>
<tabpanel>



1. Воспользуйтесь [официальной документацией](https://github.com/gitlabhq/gitlabhq/blob/master/doc/user/ssh.md#generate-an-ssh-key-pair) GitLab для локальной генерации ключевой пары.
1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Выполните команду:

   ```console
   openstack keypair create --public-key <ПУТЬ_К_ФАЙЛУ_ПУБЛИЧНОГО_КЛЮЧА> <ИМЯ_КЛЮЧЕВОЙ_ПАРЫ>
   ```

</tabpanel>
</tabs>

## Восстановление ключевой пары {params[number=1.4;position=prefix;anchor=vk-cloud-account-manage-keypairs-restore]}

<err>


Приватный ключ невозможно восстановить! Создайте новую ключевую пару и загрузите публичный ключ на ВМ.

</err>

Для восстановления доступа к виртуальной машине Linux по SSH с использованием ключевой пары воспользуйтесь инструкцией из статьи [Управление ВМ](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-recovery-access-key).

## Удаление ключевой пары {params[number=1.5;position=prefix;anchor=vk-cloud-account-manage-keypairs-delete]}

<tabs>
<tablist>
<tab>VK Cloud Аккаунт</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько ключевых пар, выбрав их с помощью флажков.

1. [Перейдите](https://cloud.vk.ru/account) в аккаунт VK Cloud.
1. Перейдите в раздел **Ключевые пары SSH**.
1. Нажмите на значок ![Корзина](../../../../../assets/trash-icon.svg "inline") в строке с удаляемым объектом.
1. Подтвердите удаление.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Выполните команду:

   ```console
   openstack keypair delete <ИМЯ_КЛЮЧЕВОЙ_ПАРЫ>
   ```

</tabpanel>
</tabs>