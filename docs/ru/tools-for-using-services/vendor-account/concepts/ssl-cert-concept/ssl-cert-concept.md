Marketplace предоставляет систему автоматического управления SSL-сертификатами для инстансов image-based приложений. Система базируется на Terraform-ресурсе [ivkcs_cert](/ru/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_cert).

Возможности системы:

- Автоматическое создание SSL-сертификатов для доменов, указанных поставщиком image-based приложения.
- Размещение SSL-сертификатов и их приватных ключей на ВМ инстансов image-based приложений.
- Настройка прав доступа к файлам SSL-сертификатов и их приватным ключам.
- Безопасное хранение приватных ключей SSL-сертификатов.
- Автоматическое обновление SSL-сертификатов перед истечением срока их действия.
- Выполнение пользовательских скриптов после обновления SSL-сертификата.

Система обеспечивает все стадии жизненного цикла SSL-сертификатов:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Стадия жизненного цикла</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Статус сертификата</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Система запрашивает SSL-сертификат у центра сертификации</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`INITIAL`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запрос валидации</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Система просит поставщика подтвердить владение доменом</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`REQUEST_VALIDATION`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ожидание валидации</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Система ожидает подтверждения от поставщика</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WAIT_VALIDATION`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размещение и использование</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">При развертывании инстанса image-based приложения система сохраняет SSL-сертификат и его ключ на ВМ инстанса в указанной поставщиком директории. Сертификат готов к использованию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READY`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мониторинг</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Система отслеживает срок действия SSL-сертификата</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READY` или `EXPIRE_SOON`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновление</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Система выполняет обновление SSL-сертификата за 30 дней до истечения его срока действия. После обновления система запускает пользовательский скрипт, если это указано поставщиком</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RENEW`</p></td>
</tr>
</tbody>
</table>

В случае ошибки при создании или обновлении SSL-сертификат переходит в статус `FAILED`.

В [руководстве по использованию SSL-сертификатов](/ru/tools-for-using-services/vendor-account/how-to-guides/ssl-cert-usage) показано, как интегрировать систему управления SSL-сертификатами в image-based приложение.
