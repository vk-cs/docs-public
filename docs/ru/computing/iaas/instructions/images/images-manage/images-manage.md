# Управление образами {params[number=1;position=prefix;anchor=iaas-images-manage]}

Образ — это файл, который содержит виртуальный диск с установленной операционной системой или другими данными. Образы используются для создания виртуальных машин в облаке.

## Создание образа {params[number=1.1;position=prefix;anchor=iaas-images-manage-create]}

VK Cloud позволяет создать образ из диска существующей виртуальной машины.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Остановите ВМ](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart), образ которой нужно создать.  
1. Перейдите в раздел **Облачные вычисления** → **Образы**.
1. Нажмите кнопку **Создать**.
1. Задайте настройки образа:

   - **Источник**: выберите **Диск**.
   - **Выберите диск**: выберите диск существующей виртуальной машины.
   - **Название образа**: укажите имя образа.

1. Нажмите кнопку **Создать образ**.

</tabpanel>
<tabpanel>



<warn>


Диск для создания образа должен быть отсоединен от виртуальной машины и иметь статус `available`.

</warn>

1. Получите `ID` диска:

   ```console
   openstack volume list
   ```

1. Создайте образ:

   ```console
   openstack image create --volume <ID_ДИСКА> <ИМЯ_ОБРАЗА>
   ```

1. Проверьте создание образа:

   ```console
   openstack image list --name <ИМЯ_ОБРАЗА>
   ```

   Успешно созданный образ должен иметь статус `active`.

</tabpanel>
</tabs>

## Импорт образа {params[number=1.2;position=prefix;anchor=iaas-images-manage-import]}

VK Cloud поддерживает загрузку собственных образов виртуальных машин с [некоторыми ограничениями](../../../../../computing/iaas/concepts/oper-system#iaas-oper-system) по операционным системам.

<warn>


Поддерживаются только образы в формате RAW. Если ваш образ в другом формате, [выполните его конвертацию](../../../../../computing/iaas/how-to-guides/packer#iaas-packer-convert-image).

</warn>

Рекомендованный способ импорта образа — с использованием CLI.

Размер загружаемого файла [ограничен](../../../../../tools-for-using-services/account/concepts/quotasandlimits#include-quotasandlimits-images-volumes).


<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления** → **Образы**.
1. Нажмите кнопку **Создать**.
1. Задайте настройки импорта:

   - **Источник**: выберите **Файл**.
   - **Выберите файл**: загрузите файл образа в формате RAW.


   - **Название образа**: укажите имя образа.

1. Нажмите кнопку **Создать образ**.

</tabpanel>
<tabpanel>



Параметры команды импорта образа зависят от необходимости поддержки резервного копирования:

- Если поддержка не нужна, выполните команду:

  ```console
  openstack image create --private --container-format bare --disk-format raw --property store=s3 --file <ФАЙЛ_ОБРАЗА> <ИМЯ_ОБРАЗА>
  ```

- Если поддержка нужна, в команду выше добавьте параметры:

  ```console
  --property hw_qemu_guest_agent=yes 
  --property os_require_quiesce=yes
  ```

</tabpanel>
</tabs>

## Экспорт образа {params[number=1.3;position=prefix;anchor=iaas-images-manage-export]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
<tab>cURL</tab>
</tablist>
<tabpanel>



1. Получите `ID` образа и формат диска `Disk Format` из списка:

   ```console
   openstack image list --long
   ```

1. Экспортируйте образ:

   ```console
   openstack image save --file <ИМЯ_ФАЙЛА>.<ФОРМАТ_ОБРАЗА> <ID_ОБРАЗА>
   ```

Если экспортированный образ не в формате RAW и вы планируете использовать его для создания ВМ в VK Cloud, [выполните конвертацию образа](../../../../../computing/iaas/how-to-guides/packer#iaas-packer-convert-image).

</tabpanel>
<tabpanel>



1. [Получите](../../../../../tools-for-using-services/api/rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`.
1. Получите `id` и `disk_format` нужного образа:

   ```console
   curl -H "X-Auth-Token:<ТОКЕН>" "https://infra.mail.ru:9292/v2/images"
   ```

1. Скачайте образ:

   ```console
   curl -H "X-Auth-Token:<ТОКЕН>" "https://infra.mail.ru:9292/v2/images/<ID_ОБРАЗА>/file" --output <ИМЯ_ФАЙЛА>.<ФОРМАТ_ОБРАЗА>
   ```

Если экспортированный образ не в формате RAW и вы планируете использовать его для создания ВМ в VK Cloud, [выполните конвертацию образа](../../../../../computing/iaas/how-to-guides/packer#iaas-packer-convert-image).

</tabpanel>
</tabs>

## Изменение статуса видимости образа {params[number=1.4;position=prefix;anchor=iaas-images-manage-status-edit]}

Изменение статуса видимости образа позволяет получить доступ к образу из нескольких проектов. Совместный доступ к образу в нескольких проектах позволяет ускорить разворачивание виртуальных машин.

В сервисе VK Cloud пользователям доступны статусы видимости образов, приведенные ниже. 

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Статус</th>
<th class="tableblock halign-left valign-top"> Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `private`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Образ только для личного доступа</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `shared`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Образ может быть использован в нескольких проектах</p></td>
</tr>
</tbody>
</table>

По умолчанию все образы имеют статус `private`. Чтобы поделиться образом с другими проектами:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления** → **Образы**.
1. Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного образа и выберите пункт **Поделиться образом**.
1. В открывшемся окне выберите тип проекта, с которым нужно поделиться образом:

   - **Мои проекты**: позволяет делиться образом с проектами, в которых вы владелец.

     Если выбран этот тип, в поле **ID проекта** выберите в списке [уникальный идентификатор проекта (PID)](../../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view) вида `mcsNNNNNNNNNN`. Доступно добавление нескольких проектов.

   - **Другие проекты**: позволяет делиться образом со всеми остальными проектами.
   
     Если выбран этот тип, в поле **ID проекта в OpenStack** укажите [Project ID](https://cloud.vk.ru/docs/tools-for-using-services/api/rest-api/endpoints#poluchenie_project_id) вида `exampled4ef0547e5b222f445`, не совпадает с уникальным идентификатором проекта. Доступно добавление нескольких проектов.
   
   
1. Нажмите кнопку **Разрешить доступ**.

</tabpanel>
<tabpanel>



1. Получите `ID` образа из списка:

   ```console
   openstack image list
   ```

1. Отобразите подробную информацию об отдельном образе:

   ```console
   openstack image show <ID_ОБРАЗА>
   ```

   Статус видимости образа отображается в строке `visibility`.

1. Измените статус образа:

   ```console
   openstack image set --shared <ID_ОБРАЗА>
   ```

1. Добавьте образ в проект:

   ```console
   openstack image add project <ID_ОБРАЗА> <ID_ПРОЕКТА>
   ```

1. Подтвердите добавление образа в проект. Для этого пользователь принимающего проекта должен выполнить команду:

   ```console
   openstack image set --accept <ID_ОБРАЗА>
   ```

Для просмотра проектов, имеющих доступ к образу, выполните команду:

```console
openstack image member list <ID_ОБРАЗА>
```

</tabpanel>
</tabs>

## Удаление образа {params[number=1.5;position=prefix;anchor=iaas-images-manage-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления** → **Образы**.
1. Выполните одно из действий для нужного образа:

   - Выберите с помощью флажка образ, затем нажмите кнопку **Удалить**.
   - Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного образа и выберите пункт **Удалить образ**.

1. Нажмите кнопку **Подтвердить**.

</tabpanel>
<tabpanel>



Чтобы удалить образ, не прикрепленный к проектам:

```console
openstack image delete <ID_ОБРАЗА>
```

Чтобы удалить образ из проекта:

```console
openstack image remove project <ID_ОБРАЗА> <ID_ПРОЕКТА>
```

</tabpanel>
</tabs>
