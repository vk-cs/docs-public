# Метатеги образов {params[number=1;position=prefix;anchor=iaas-image-metadata]}

Образ может иметь метатеги, влияющие на конфигурацию виртуальной машины и гостевой операционной системы. Метатеги задаются при создании или редактировании образа.

## Поддерживаемые метатеги образов {params[number=1.1;position=prefix;anchor=iaas-image-metadata-supported]}

Виды метатегов образов ВМ:

- `os_*`: настройки гостевой операционной системы (ОС);
- `hw_*`: настройки виртуальной машины;
- `mcs_*`: свойства ВМ, используемые для сортировки в личном кабинете VK Cloud;
- остальные метатеги, влияющие на работу с образом.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 60%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Значение по умолчанию</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`os_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тип создаваемой из образа гостевой ОС внутри виртуальной машины. Влияет на конфигурацию ВМ. Например, для Windows будут включены специальные возможности гипервизора для улучшения стабильности и производительности гостевой ОС</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зависит от ОС</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs_os_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип гостевой ОС внутри ВМ. Используется для сортировки в личном кабинете</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`os_distro`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дистрибутив создаваемой из образа гостевой ОС внутри виртуальной машины. Влияет на конфигурацию ВМ, например, на типы виртуальных сетевых устройств</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs_os_distro`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дистрибутив гостевой ОС внутри ВМ. Используется для сортировки в личном кабинете</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`os_version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Версия гостевой ОС внутри виртуальной машины</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs_os_version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Версия гостевой ОС внутри ВМ. Используется для сортировки в личном кабинете</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`os_admin_user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пользователь внутри гостевой ОС с правами администратора; пароль может быть установлен через [личный кабинет](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-password)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`os_require_quiesce`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Признак, отвечающий за заморозку файловой системы перед снятием снимков подключенных дисков. Если `yes`, то при неудачной заморозке файловой системы операция создания снимков будет отменена</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`no`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`hw_qemu_guest_agent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Признак наличия QEMU-агента внутри гостевой ОС. Если `True`, делает доступными возможности смены пароля пользователя и заморозки файловой системы для резервного копирования</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`False`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`hw_video_model`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Модель видеоадаптера, эмулируемого для гостевой ОС. Для образов Windows на ВМ с vGPU требуется значение `none`, так как эмулируемый видеоадаптер конфликтует с vGPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зависит от гипервизора</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs_name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя образа, которое отображается пользователю личного кабинета</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"></p></td>
</tr>
</tbody>
</table>

### Заполнение os_distro и os_version {params[number=1.1.1;position=prefix;anchor=iaas-image-metadata-find-param]}

Чтобы найти значения метатегов `os_distro` и `os_version`, воспользуйтесь, например, свободным ПО [libosinfo](https://libosinfo.org):

1. Установите пакет для работы с libosinfo, подходящий для вашего компьютера, например:

   - [libosinfo-1.0-0](https://installati.one/install-libosinfo-1.0-0-ubuntu-22-04/) для ОС Ubuntu 22.04;
   - [libosinfo-bin](https://linux-packages.com/ubuntu-24-04/package/libosinfo-bin) для ОС Ubuntu 24.04 LTS.

   В рамках пакета на компьютер будет установлена копия базы данных libosinfo.

1. Запросите в libosinfo данные об интересующей вас ОС, например Ubuntu 24.XX, выполнив команду:

   ```console
   osinfo-query os | grep -i ubuntu24
   ```

   Пример вывода команды:

   | Short ID    | Name             | Version | Ссылка на сайт                 |
   |-------------|------------------|---------|--------------------------------|
   | ubuntu24.04 | Ubuntu 24.04 LTS | 24.04   | http://ubuntu.com/ubuntu/24.04 |
   | ubuntu24.10 | Ubuntu 24.10     | 24.10   | http://ubuntu.com/ubuntu/24.10 |

   1. Используйте значение `Short ID` для определения метатега `os_distro` и `Version` для метатега `os_version`.

<info>


Если в локальной копии базы данных libosinfo не нашлось сведений о нужной версии ОС, возможно, копия устарела. Попробуйте обновить пакет для работы с libosinfo.

</info>

## Установка метатега {params[number=1.2;position=prefix;anchor=iaas-image-metadata-install]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Получите `ID` образа из списка:

   ```console
   openstack image list
   ```

1. Получите подробную информацию о нужном образе:

   ```console
   openstack image show <ID_ОБРАЗА>
   ```

   Присвоенные метатеги отображаются в строке `properties`.

1. Задайте метатег:

   ```console
   openstack image set --property <ИМЯ_МЕТАТЕГА>=<ЗНАЧЕНИЕ> <ID_ОБРАЗА>
   ```

</tabpanel>
</tabs>

<details>
<summary>Пример установки метатегов для образа ВМ Windows с драйверами `virtio`</summary>


1. Определите версию ОС Windows:
  
   ```shell
   systeminfo
   ```
  
1. Выберите нужное значение `Short ID` для метатега `os_distro` из таблицы выше.
1. [Создайте](../../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage) образ.
1. Установите метатеги:
  
   ```shell
   openstack image set --property <ИМЯ_МЕТАТЕГА>=<ЗНАЧЕНИЕ> <ID_ОБРАЗА>
   ```
  
   Пример:
  
   ```shell
   openstack image set --property os_type="windows" --property os_distro="win2k16" --property os_require_quiesce="yes" --property hw_vif_model="virtio" <ID_ОБРАЗА>
   ```
  
1. Проверьте информацию об образе:
  
   ```console
   openstack image show <ID_ОБРАЗА>
   ```
  
   Пример результата:
  
   ```shell
   | properties | hw_vif_model=virtio, os_distro=win2k16, os_require_quiesce=yes, os_type=windows |
   ```
</details>

## Удаление метатега {params[number=1.3;position=prefix;anchor=iaas-image-metadata-delete]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Получите `ID` образа из списка:

   ```console
   openstack image list
   ```

1. Получите подробную информацию о нужном образе:

   ```console
   openstack image show <ID_ОБРАЗА>
   ```

   Присвоенные метатеги отображаются в строке `properties`.

1. Удалите метатег:

   ```console
   openstack image unset --property <ИМЯ_МЕТАТЕГА> <ID_ОБРАЗА>
   ```

</tabpanel>
</tabs>