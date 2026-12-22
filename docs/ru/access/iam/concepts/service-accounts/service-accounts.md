# Сервисные учетные записи {params[number=1;position=prefix;anchor=iam-concepts-service-accounts]}

Сервисные учетные записи (СУЗ) — специальные учетные записи, предназначенные для программ. От имени СУЗ программы могут управлять ресурсами VK Cloud и взаимодействовать друг с другом без участия человека. СУЗ помогают автоматизировать такое взаимодействие.

СУЗ позволяют пройти авторизацию в API и CLI с помощью логина и пароля. Авторизоваться с помощью СУЗ в личном кабинете VK Cloud нельзя.

Доступ программ к ресурсам VK Cloud ограничивается рамками роли, назначенной СУЗ. Для СУЗ можно назначить [любую пользовательскую роль](../rolesandpermissions#iam-concepts-rolesandpermissions), кроме роли `Владелец проекта`.

В зависимости от роли в проекте пользователь в личном кабинете может:

- [создавать](../../instructions/service-account-manage#service-account-create) СУЗ;
- [просматривать](../../instructions/service-account-manage#service-account-view-list) список СУЗ проекта;
- [просматривать](../../instructions/service-account-manage#service-account-view-card) карточку СУЗ;
- [скачивать](../../instructions/service-account-manage#service-account-download-rc-file) на свое устройство OpenStack RC-файл, необходимый для использования API;
- [настраивать](../../instructions/service-account-manage#service-account-authorize) окружение для доступа к API от имени СУЗ;
- [удалять](../../instructions/service-account-manage#service-account-delete) СУЗ.

Эти же действия можно выполнять [через API](../../../../tools-for-using-services/api/api-spec/api-service-users#api-spec-service-users).

Права на управление СУЗ в зависимости от роли в проекте:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Роли</th>
<th class="tableblock halign-left valign-top">Создание и удаление СУЗ</th>
<th class="tableblock halign-left valign-top">Просмотр списка и карточек СУЗ, скачивание OpenStack RC-файла</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Владелец проекта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Суперадминистратор</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Администратор пользователей (IAM)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Администратор проекта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Наблюдатель</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Список всех СУЗ в проекте доступен в разделе личного кабинета **Управление доступами** на вкладке **Сервисные пользователи**. Эта вкладка отображается только для пользователей с ролью из таблицы выше и верифицированными почтой и номером телефона.

В проекте можно создать до 300 СУЗ.
