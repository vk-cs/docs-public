# Регионы {params[number=1;position=prefix;anchor=tools-account-concepts-regions]}

Регион — географическая область, объединяющая [зоны доступности](../../../../start/concepts/architecture#architecture-az).

Регион назначается каждому [проекту](../projects#tools-account-concepts-projects) автоматически и зависит от URL сайта, на котором владелец проекта [зарегистрировал](../../../../intro/onboarding/account#onboarding-account) свой аккаунт.

Создавать объекты (например, виртуальные машины) можно только в зоне доступности региона, в котором был создан проект.

<warn>


Все регионы имеют единую базу пользователей. Невозможно зарегистрировать учетные записи с одной и той же почтой в разных регионах.

</warn>

Доступны следующие регионы:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Регион</th>
<th class="tableblock halign-left valign-top"> Зоны доступности</th>
<th class="tableblock halign-left valign-top"> URL сайта</th>
<th class="tableblock halign-left valign-top"> Валюта проектов</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Москва</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `GZ1`

`MS1`

`ME1`

`PA2`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> https://cloud.vk.ru</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Рубли</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Казахстан</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `QAZ`

`KTP`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> https://vkcloud.kz

https://kz.cloud.vk.kz</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тенге</p></td>
</tr>
</tbody>
</table>

У проектов, созданных в разных регионах, различаются:

- набор доступных сервисов;
- набор [квот](../quotasandlimits#tools-account-concepts-quotasandlimits);
- адреса [эндпоинтов VK Cloud API](../../../api/rest-api/endpoints#rest-api-endpoints);
- имя региона в файлах конфигурации [openrc](../../../cli/openstack-cli#openstack-authorize) и [Terraform](../../../terraform/quick-start#terraform-quick-start).

<warn>


Объединить виртуальные сети проектов из разных регионов стандартными способами невозможно. Сетевую связность между такими проектами можно настроить при помощи [VPN-туннеля](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel).

</warn>
