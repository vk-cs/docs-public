# События компонента Nova {params[number=1;position=prefix;anchor=event-log-nova]}

События, которые [сервис управления вычислительными ресурсами](../../../../../computing/iaas/instructions/vm#iaas-vm) передает в Cloud Audit.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Событие</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-vm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-vm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-vm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-action`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполнено действие с ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-create-console`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана консоль ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-create-or-update-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Созданы или обновлены метаданные ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-delete-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены метаданные ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-attach-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подключен интерфейс ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-detach-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отключен интерфейс ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-clear-password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сброшен пароль ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-attach-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">К ВМ подключен диск</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-detach-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">От ВМ отключен диск</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-update-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен диск ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан шаблон конфигурации ВМ (flavor)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален шаблон конфигурации ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен шаблон конфигурации ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-modify-access`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменен доступ к шаблону конфигурации ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-create-extraspecs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Добавлены дополнительные спецификации в шаблон конфигурации ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-delete-extraspecs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены дополнительные спецификации из шаблона конфигурации ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-update-extraspecs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены дополнительные спецификации в шаблоне конфигурации ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`keypair-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана ключевая пара</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`keypair-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена ключевая пара</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aggregate-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан агрегат (aggregate)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aggregate-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален агрегат</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aggregate-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен агрегат</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`external-event`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Произошло внешнее событие</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`assisted-volume-snapshots-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">С помощью эмулятора или гипервизора созданы снимки состояния тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`assisted-volume-snapshots-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">С помощью эмулятора или гипервизора удалены снимки состояния тома</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-migration-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запущена миграция ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-migration-abort`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Прервана миграция ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`quota-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена квота</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`quota-class-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлены квоты для класса квот</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`quota-revert-to-default`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Квота сброшена до значения по умолчанию</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server-groups-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Созданы группы серверов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server-groups-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены группы серверов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tags-replace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Заменены все теги</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tags-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалены все теги</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tag-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Заменен тег</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tag-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален тег</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана группа безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена группа безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена группа безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-security-group-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано правило группы безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-security-group-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено правило группы безопасности</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-floating-ip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан [Floating IP-адрес](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-floating-ip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален Floating IP-адрес</p></td>
</tr>
</tbody>
</table>
