# Ролевая модель управления доступом {params[number=1;position=prefix;anchor=iam-concepts-rolesandpermissions]}

Сразу после создания [проекта](../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) в нем присутствует только один пользователь — его владелец. Этот пользователь может [приглашать](../../../../tools-for-using-services/account/instructions/project-settings/invite#tools-account-project-invite) в проект других участников, назначив им роли и разрешения. Роли и разрешения определяют доступные пользователю права при работе с функциональностью личного кабинета и с облачными сервисами.

*Роль* — это определенный набор разрешений на выполнение операций с ресурсами VK Cloud.

*Разрешение* позволяет пользователю выполнять только одну операцию в определенном сервисе или компоненте.

С полным списком ролей и разрешений вы можете ознакомиться в справочниках:

- [Справочник ролей](../roles-reference#iam-roles-reference).
- [Справочник разрешений](../permissions-reference#iam-permissions-reference).

У каждой роли и каждого разрешения есть:

- название в личном кабинете, которое используется для назначения или удаления роли через графический интерфейс;
- техническое название, которое используется для управления проектом и сервисами через [API](../../../../tools-for-using-services/api#tools-api) и [Terraform](../../../../tools-for-using-services/terraform#tools-terraform).

<details>
<summary>Примеры</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Название в личном кабинете</th>
<th class="tableblock halign-left valign-top"> Техническое название</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Владелец проекта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `mcs_owner`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Администратор биллинга</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `mcs_admin_billing`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Управление группами домена</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `domain_groups_modify`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Просмотр свойства инстанса Kafka</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dp_kafka_instances_view`</p></td>
</tr>
</tbody>
</table>
</details>

Один и тот же пользователь может быть участником нескольких проектов и иметь в них разные роли и разрешения. Одному участнику может быть назначено несколько ролей и разрешений в одном проекте, в этом случае права суммируются.

Кроме пользователей, в проект также могут быть добавлены [сервисные учетные записи](../service-accounts#iam-concepts-service-accounts) (СУЗ), предназначенные для взаимодействия между программами и сервисами. Для СУЗ назначаются любые роли и разрешения, за исключением роли `Владелец проекта`.

Список участников проекта и назначенных им ролей и разрешений можно [посмотреть](../../instructions/access-manage#iam-access-manage) на странице **Управление доступами** личного кабинета.
