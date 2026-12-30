# Приватный DNS {params[number=1;position=prefix;anchor=dns-private-dns]}


Приватный DNS в VK Cloud — функциональность DNS-сервера, работающего в проектных сетях VK Cloud. Позволяет обращаться к инстансам по DNS-именам.

Сервис поддерживает настройку приватной зоны и имен портов виртуальных машин. DNS-сервер отвечает по тем же адресам, что и порты DHCP в сети. Для работы приватного DNS в сети должен быть включен DHCP-сервер.


<warn>


В [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) для подсетей с включенным приватным DNS есть лимит на количество DNS-запросов — не более 200 запросов в секунду (QPS). Все запросы сверх этого лимита будут отклонены.

</warn>

## Редактирование имени зоны для сети {params[number=1.1;position=prefix;anchor=dns-private-dns-zone]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Откройте карточку сети, нажав на ее имя в общем списке.
1. Перейдите на вкладку **Настройка сети**.
1. Введите имя зоны в поле **Зона**.
1. Нажмите кнопку **Сохранить изменения**.

<warn>


Максимальная длина имени зоны — 253 символа. Состоит из блоков вида `[a-z0-9-]+\\.`. Максимальная длина блока — 63 символа. Блок не может начинаться и заканчиваться на `-`.

</warn>

## Настройка DNS-имени {params[number=1.2;position=prefix;anchor=dns-private-dns-name]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Есть несколько способов настройки DNS-имени:

Через ВМ:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Начните [создавать новую виртуальную машину](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create). На шаге **Настройки сети** укажите имя в поле **DNS-имя**.

Через настройки порта:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Сети**.
1. Откройте карточку сети, нажав на ее имя в общем списке.
1. Откройте карточку подсети, нажав на ее имя в общем списке.
1. Перейдите на вкладку **Порты**.
1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужного порта и выберите пункт **Редактировать порт**.
1. Укажите имя в поле **DNS-имя**.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. Получите список портов инстанса, выполнив команду:

   ```console
   openstack port list --server <ID_СЕРВЕРА>
   ```

1. Выполните команду:

   ```console
   openstack port set --dns-name <DNS-ИМЯ> <ID_ПОРТА>
   ```

</tabpanel>
</tabs>

<warn>


Максимальная длина имени — 63 символа. Допустимы только цифры, маленькие латинские буквы и тире `-`.

</warn>
