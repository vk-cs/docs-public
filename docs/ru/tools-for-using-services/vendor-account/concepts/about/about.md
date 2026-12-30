Поставщики решений — это компании и разработчики, предлагающие готовые программные продукты и сервисы для развертывания в VK Cloud.

*Кабинет поставщика* VK Cloud — это отдельный инструмент для поставщиков сервисов из [магазина приложений](/ru/applications-and-services/marketplace/concepts/about), который позволяет:

* добавлять новые сервисы;
* обновлять существующие сервисы;
* переносить сервисы в архив;
* просматривать статистику по основным метрикам;
* выгружать отчеты об использовании сервисов.

Для поставщика доступ к перечисленным возможностям определен [ролевой моделью](#xaas_vendor_roles).

Сервисы, добавленные через кабинет поставщика, отображаются в разделе **Магазин приложений** в личном кабинете облачной платформы.

## Роли пользователей {params[anchor=xaas_vendor_roles]}

В зависимости от назначенной им роли поставщики получают доступ к разным разделам кабинета:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Раздел</th>
<th class="tableblock halign-left valign-top"> Разработчик</th>
<th class="tableblock halign-left valign-top"> Администратор биллинга</th>
<th class="tableblock halign-left valign-top"> Администратор</th>
<th class="tableblock halign-left valign-top"> Суперадминистратор</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Информационная панель</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Управление сервисами</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Управление пользователями</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Отчеты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Изменить роль других пользователей-поставщиков можно только при наличии административной роли:
- Пользователи-поставщики с ролью `Суперадминистратор` могут назначить другим любую из ролей.
- Пользователи-поставщики с ролью `Администратор` могут назначить другим только роли `Разработчик` и `Администратор`.

