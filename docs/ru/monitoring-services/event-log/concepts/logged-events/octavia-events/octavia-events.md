# События компонента Octavia {params[number=1;position=prefix;anchor=event-log-octavia]}

События, которые [сервис балансировки нагрузки](../../../../../networks/balancing#balancing) передает в Cloud Audit.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`batch-update-members`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполнено пакетное обновление объектов балансировщика</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален объект балансировщика</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален пул</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален прослушиватель</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-flavor-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан вариант конфигурации (flavor profile) балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-flavor-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен вариант конфигурации балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-flavor-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален вариант конфигурации балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`configure-amphora`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сконфигурирован инстанс балансировщика нагрузки (Amphora)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`failover-amphora`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс балансировщика нагрузки подключен повторно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-an-l7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана политика L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-l7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена политика L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-l7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена политика L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален объект мониторинга</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reset-quota`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Квота установлена повторно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален балансировщик нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`failover-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Балансировщик нагрузки подключен повторно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-an-l7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано правило L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-l7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлено правило L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-l7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено правило L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан тип (flavor) балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен тип балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален тип балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан балансировщик нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен балансировщик нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален балансировщик нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-load-balancer-cascade`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполнено каскадное удаление балансировщика нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан прослушиватель</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен прослушиватель</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален прослушиватель</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан пул</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен пул</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален пул</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создан объект мониторинга</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен объект мониторинга</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удален объект мониторинга</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В пул добавлен объект</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлен объект пула</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Из пула удален объект</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-layer-7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создана политика уровня L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-layer-7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена политика уровня L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-layer-7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена политика уровня L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-layer-7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создано правило уровня L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-layer-7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлено правило уровня L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-layer-7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалено правило уровня L7</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quota`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновлена квота</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quota`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалена квота</p></td>
</tr>
</tbody>
</table>
