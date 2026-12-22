# События сервиса IAM {params[number=1;position=prefix;anchor=event-log-iam]}

Cloud Audit позволяет собирать в реальном времени события сервиса IAM, связанные с управлением аутентификацией и авторизацией пользователей:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 37.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Событие</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Где отображается</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user-signin` с параметром `success == yes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Вход пользователя в аккаунт</p></td>
<td class="tableblock halign-left valign-top" rowspan="6"><p class="tableblock">Журналы событий всех проектов, к которым имеет доступ пользователь</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user-signin` с параметром `success == no`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Неудачная попытка входа пользователя в аккаунт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user-signout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выход пользователя из аккаунта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tfa-enable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Включение двухфакторной авторизации для аккаунта пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tfa-disable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отключение двухфакторной авторизации для аккаунта пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password-change`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение пароля учетной записи пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invite_create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание приглашения пользователя в проект</p></td>
<td class="tableblock halign-left valign-top" rowspan="3"><p class="tableblock">Журнал событий проекта, куда приглашен пользователь</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invite_update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Изменение приглашения пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invite_remove`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление приглашения пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update_user_in_project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Назначение роли пользователю в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Журнал событий проекта</p></td>
</tr>
</tbody>
</table>
