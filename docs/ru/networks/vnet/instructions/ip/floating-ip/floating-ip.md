# Floating IP-адреса {params[number=1;position=prefix;anchor=vnet-floating-ip]}

Вы можете управлять Floating IP-адресами: просматривать, добавлять в проект и убирать их из проекта, а также привязывать и отвязывать эти IP-адреса.

## Просмотр списка Floating IP-адресов {params[number=1.1;position=prefix;anchor=vnet-floating-ip-view]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный IP-адрес.
1. Перейдите в раздел **Виртуальные сети** → **IP-адреса**.
1. Перейдите на вкладку **Floating IP**.

   Будет отображен список Floating IP-адресов (столбец **Внешний IP**).

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Выполните команду:

   ```console
   openstack floating ip list
   ```

</tabpanel>
</tabs>

## Добавление Floating IP-адреса в проект {params[number=1.2;position=prefix;anchor=vnet-floating-ip-add]}

<warn>


Floating IP-адрес назначается из общего пула случайным образом.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный IP-адрес.
1. Перейдите в раздел **Виртуальные сети** → **IP-адреса**.
1. Перейдите на вкладку **Floating IP**.
1. Нажмите кнопку **Добавить IP в проект**.
1. (Опционально) Добавьте описание.
1. Нажмите кнопку **Добавить IP**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

1. Выполните команду:

   ```console
   openstack floating ip create ext-net
   ```

</tabpanel>
</tabs>

## Редактирование описания Floating IP-адреса {params[number=1.3;position=prefix;anchor=vnet-floating-ip-edit]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный IP-адрес.
1. Перейдите в раздел **Виртуальные сети** → **IP-адреса**.
1. Перейдите на вкладку **Floating IP**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного Floating IP-адреса и выберите пункт **Редактировать описание**.
1. Задайте описание.
1. Нажмите кнопку **Сохранить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Получите](#vnet-floating-ip-view) список Floating IP-адресов. Найдите в списке идентификатор Floating IP-адреса, для которого нужно отредактировать описание.
1. Выполните команду:

   ```console
   openstack floating ip set <ID_FLOATING_IP-АДРЕСА> --description "<ОПИСАНИЕ>"
   ```

</tabpanel>
</tabs>

## Установка меток для биллинга {params[number=1.4;position=prefix;anchor=vnet-floating-ip-labels]}


[Метки для биллинга](/ru/intro/billing/concepts/balance#billing-details-labels) — это пары ключ/значение, которые помогают анализировать расходы по ресурсам VK Cloud и разделять их на логические группы. Ключ отвечает за категорию, по которой вы группируете расходы (например, проект или среда), а значение — за показатель внутри этой категории. Метки отображаются в [гранулярном отчете](/ru/intro/billing/concepts/balance#billing-details) о потреблении ресурсов.

Метки можно установить только для уже существующих ресурсов. У ресурса может быть более одной метки.



<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Выберите проект, где находится нужный IP-адрес.
1. Перейдите в раздел **Виртуальные сети** → **IP-адреса**.
1. Перейдите на вкладку **Floating IP**.
1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного Floating IP-адреса и выберите пункт **Добавить метки биллинга**.
1. Назначьте Floating IP-адресу метку для биллинга одним из способов:

   
   
   - Добавьте новую метку: укажите ключ и значение метки и нажмите на значок ![ ](/ru/assets/plus-icon.svg "inline").
   - Используйте существующую метку: включите опцию **Показать созданные метки** и отметьте нужные метки.
   
   

1. Нажмите кнопку **Добавить**.

   Добавленная метка отобразится в столбце **Метки биллинга** в строке с Floating IP-адресом.

</tabpanel>
</tabs>

## Привязка Floating IP-адреса {params[number=1.5;position=prefix;anchor=vnet-floating-ip-associate]}

<warn>


Floating IP-адрес можно привязать только к порту, который находится в подсети, подключенной к маршрутизатору с доступом к той же [внешней сети](../../../concepts/net-types#vnet-net-types-external-net), к которой относится Floating IP-адрес.

Если маршрутизатор не имеет доступа к внешней сети, привязать Floating IP-адрес не удастся.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный IP-адрес.
1. Перейдите в раздел **Виртуальные сети** → **IP-адреса**.
1. Перейдите на вкладку **Floating IP**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для Floating IP-адреса, у которого в столбце **Внутренний IP** указано `Не привязан`, и выберите пункт **Привязать IP**.

   <info>

   
   Непривязанные IP-адреса также содержат ссылку на привязку в соседнем столбце. Чтобы привязать Floating IP-адрес к другому внутреннему IP-адресу, сначала [отвяжите](#vnet-floating-ip-disassociate) его от текущего.
   

   </info>

1. Из выпадающего списка выберите порт OpenStack с внутренним IP-адресом, к которому выполняется привязка.
   
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Получите](#vnet-floating-ip-view) список Floating IP-адресов. Найдите в списке идентификатор Floating IP-адреса, который нужно привязать к порту.
1. [Получите](../../ports#vnet-ports) список портов. Найдите в списке идентификатор порта, к которому нужно привязать Floating IP-адрес.
1. Выполните команду:

   ```console
   openstack floating ip set <ID_FLOATING_IP-АДРЕСА> --port <ID_ПОРТА>
   ```

</tabpanel>
</tabs>

## Отвязка Floating IP-адреса {params[number=1.6;position=prefix;anchor=vnet-floating-ip-disassociate]}

<warn>


Существующие Floating IP-адреса тарифицируются, даже если они не назначены какому-либо порту. Если отвязанный Floating IP-адрес вам больше не нужен, [удалите](#vnet-floating-ip-delete) его.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный IP-адрес.
1. Перейдите в раздел **Виртуальные сети** → **IP-адреса**.
1. Перейдите на вкладку **Floating IP**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для Floating IP-адреса, который привязан к внутреннему IP-адресу, и выберите пункт **Отвязать IP**.
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Получите](#vnet-floating-ip-view) список Floating IP-адресов. Найдите в списке идентификатор Floating IP-адреса, который нужно отвязать от порта.
1. Выполните команду:

   ```console
   openstack floating ip unset <ID_FLOATING_IP-АДРЕСА> --port
   ```

</tabpanel>
</tabs>

## Удаление Floating IP-адреса из проекта {params[number=1.7;position=prefix;anchor=vnet-floating-ip-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный IP-адрес.
1. Перейдите в раздел **Виртуальные сети** → **IP-адреса**.
1. Перейдите на вкладку **Floating IP**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного Floating IP-адреса и выберите пункт **Убрать IP из проекта**. Чтобы отвязать сразу несколько IP-адресов, выберите их с помощью флажков и нажмите кнопку **Убрать IP из проекта**.
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Получите](#vnet-floating-ip-view) список Floating IP-адресов. Найдите в списке идентификатор Floating IP-адреса, который нужно удалить из проекта.
1. Выполните команду:

   ```console
   openstack floating ip delete <ID_FLOATING_IP-АДРЕСА>
   ```

</tabpanel>
</tabs>
