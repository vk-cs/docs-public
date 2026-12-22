# Операционные системы {params[number=1;position=prefix;anchor=iaas-oper-system]}

В VK Cloud при создании виртуальной машины можно выбрать операционную систему семейства Microsoft Windows или Linux. Для создания ВМ с операционной системой, которой нет в списке VK Cloud, используйте файл [образа](../../../../computing/iaas/concepts/image-vm#iaas-image-vm) виртуальной машины с нужной ОС.

В VK Cloud поддерживается миграция ОС Windows серверных версий:

- Windows Server 2008 / 2008 R2;
- Windows Server 2012 / 2012 R2;
- Windows Server 2016;
- Windows Server 2019;
- Windows Server 2022.

<warn>


В VK Cloud невозможно использовать операционные системы Windows 7 / 8 / 8.1 / 10 / 11. Это ограничение установлено для всех проектов и не может быть снято.

</warn>

## Учетная запись по умолчанию {params[number=1.1;position=prefix;anchor=iaas-oper-system-default-account]}

В операционных системах образов VK Cloud (кроме ОС Bitrix) учетная запись `root` заблокирована в целях безопасности и добавлена учетная запись для использования по умолчанию.

Имя учетной записи по умолчанию вы можете посмотреть в списке ниже или в окне [установки пароля](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-password) в личном кабинете VK Cloud.

<details>
<summary>Список учетных записей по умолчанию для разных ОС</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Операционная система</th>
<th class="tableblock halign-left valign-top">Имя пользователя</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">AlmaLinux</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">almalinux</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ALT Linux</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">altlinux</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Astra Linux</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">astra</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bitrix</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">root</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">CentOS</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">centos</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Fedora</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">fedora</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">FreeBSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">freebsd</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">openSUSE</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">opensuse</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ubuntu</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ubuntu</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">РЕД ОС</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">redos</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Windows</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Admin</p></td>
</tr>
</tbody>
</table>
</details>

## Лицензии {params[number=1.2;position=prefix;anchor=iaas-oper-system-licenses]}

VK Cloud обладает правом лицензировать программное обеспечение на основании соглашений с компаниями:

- Microsoft (Microsoft Services Provider License Agreement — SPLA);
- РЕД СОФТ;
- BaseALT;
- Астра Линукс.

Подробнее — в разделе [Лицензии для ВМ](../../../../computing/vm-licenses#vm-licenses).