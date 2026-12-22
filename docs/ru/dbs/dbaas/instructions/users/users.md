# Управление пользователями {params[number=1;position=prefix;anchor=dbaas-users]}

Чтобы разграничить доступ к данным, вы можете добавить пользователей для инстанса БД и назначить им доступ к тем или иным базам данных, созданным на инстансе. Для всех типов СУБД, кроме Redis, первый пользователь для инстанса БД создается при [добавлении инстанса](../create#dbaas-create).

<warn>


На инстансах Redis 6 доступны только [создание](#dbaas-users-add) и [удаление](#dbaas-users-delete) пользователей. Для Redis 5 никакие операции по управлению пользователями недоступны.

</warn>

## Просмотр списка пользователей {params[number=1.1;position=prefix;anchor=dbaas-users-list]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Нажмите на имя нужного инстанса БД.
1. На странице инстанса перейдите на вкладку **Пользователи**.

Отобразится список пользователей и доступных им БД.

</tabpanel>
</tabs>

## Добавление пользователя {params[number=1.2;position=prefix;anchor=dbaas-users-add]}

При добавлении пользователю назначаются доступные ему БД. В этих БД пользователь будет иметь полный набор разрешений.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Нажмите на имя нужного инстанса БД.
1. На странице инстанса перейдите на вкладку **Пользователи**.
1. Нажмите кнопку **Добавить**.
1. Задайте имя пользователя.

   Требования к имени:

   - Может содержать только цифры, заглавные, строчные латинские буквы и символ нижнего подчеркивания.
   - Не может быть длиннее 16 символов.
   - Не может начинаться с `mcs_`.
   - Не может быть из списка запрещенных имен:

      <table class="tableblock frame-all grid-all stretch">
      <colgroup>
      <col style="width: 14.2857%;">
      <col style="width: 85.7143%;">
      </colgroup>
      <tbody>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">PostgreSQL</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`os_admin`, `root`, `postgres`, `replicator`</p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">MySQL</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`clusterrepuser` (запрещено только для кластерной конфигурации), `os_admin`, `root`</p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">ClickHouse</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`os_admin`, `root`, `default`, `replicator`</p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">MongoDB</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`os_admin`, `root`</p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">Tarantool</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`os_admin`, `root`, `admin`, `guest`, `replicator`</p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">OpenSearch</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`os_admin`, `root`, `dbaasadmin`</p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">Redis</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`default`, `os_admin`, `root`</p></td>
      </tr>
      </tbody>
      </table>

1. Придумайте или сгенерируйте пароль.

   Требования к паролю:

   - Должен состоять как минимум из 16 символов.
   - Может содержать только заглавные и строчные буквы латинского алфавита, цифры и спецсимволы `.`, `,`, `!`, `$`, `&`, `*`, `(`, `)`, `-`, `+`, `=`.
   - Должен содержать хотя бы одну заглавную букву, строчную букву, цифру и спецсимвол.

   Если пароль будет утерян, его можно [изменить](#dbaas-users-change-password). Восстановить пароль нельзя.

1. Выберите из списка базы данных, которые будут доступны пользователю.
1. Нажмите кнопку **Создать пользователя**.

</tabpanel>
</tabs>

## Изменение списка доступных БД {params[number=1.3;position=prefix;anchor=dbaas-users-change-db]}

Для пользователя можно изменить список доступных ему баз данных инстанса.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Нажмите на имя нужного инстанса БД.
1. На странице инстанса перейдите на вкладку **Пользователи**.
1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного пользователя и выберите пункт **Редактировать пользователя**.
1. Отредактируйте список доступных БД.
1. Нажмите кнопку **Сохранить**.

После назначения новой БД пользователь получает полные разрешения в ней.

</tabpanel>
</tabs>

## Изменение пароля пользователя {params[number=1.4;position=prefix;anchor=dbaas-users-change-password]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Нажмите ![](../../../../assets/more-icon.svg "inline") для инстанса.

   Дальнейшие действия зависят от того, есть ли в меню опция **Изменить пароль**. Для некоторых типов СУБД и конфигураций пароль пользователя можно изменить только на странице самого инстанса.

   <tabs>
   <tablist>
   <tab>Опция есть в меню</tab>
   <tab>Опции нет в меню</tab>
   </tablist>
   <tabpanel>
   
   

   1. Выберите опцию **Изменить пароль**.
   1. В открывшемся окне выберите пользователя из списка.
   1. Задайте или сгенерируйте новый пароль.

      Требования к паролю:

      - Должен состоять как минимум из 16 символов.
      - Может содержать только заглавные и строчные буквы латинского алфавита, цифры и спецсимволы `.`, `,`, `!`, `$`, `&`, `*`, `(`, `)`, `-`, `+`, `=`.
      - Должен содержать хотя бы одну заглавную букву, строчную букву, цифру и спецсимвол.

   1. Нажмите кнопку **Изменить пароль**.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Нажмите на имя нужного инстанса БД.
   1. На странице инстанса перейдите на вкладку **Пользователи**.
   1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного пользователя и выберите пункт **Изменить пароль**.
   1. Задайте или сгенерируйте новый пароль.

      Требования к паролю:

      - Должен состоять как минимум из 16 символов.
      - Может содержать только заглавные и строчные буквы латинского алфавита, цифры и спецсимволы `.`, `,`, `!`, `$`, `&`, `*`, `(`, `)`, `-`, `+`, `=`.
      - Должен содержать хотя бы одну заглавную букву, строчную букву, цифру и спецсимвол.

   1. Нажмите кнопку **Задать пароль**.

    
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Удаление пользователя {params[number=1.5;position=prefix;anchor=dbaas-users-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько пользователей, выбрав их с помощью флажков.

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный инстанс БД.
1. Перейдите в раздел **Базы данных** → **Инстансы баз данных**.
1. Нажмите на имя нужного инстанса БД.
1. На странице инстанса перейдите на вкладку **Пользователи**.
1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного пользователя и выберите пункт **Удалить пользователя**.
1. Подтвердите удаление.

</tabpanel>
</tabs>