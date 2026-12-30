# Ограничение трафика {params[number=1;position=prefix;anchor=vnet-traffic-limiting]}

## Использование IP Source Guard {params[number=1.1;position=prefix;anchor=vnet-traffic-limiting-source-guard]}

Для портов OpenStack можно указать список IP-адресов, которые будут использоваться [IP Source Guard](../../../../networks/vnet/instructions/source-guard#vnet-source-guard).
Через порт будет проходить только тот трафик, IP-адрес источника которого содержится в этом списке. Это помогает защититься от атак с подменой IP-адреса.

Например, можно разрешить:

- Только трафик с виртуальной машины, которая использует порт OpenStack.
- Весь трафик, который проходит через виртуальную машину (`0.0.0.0/0`). Это может быть полезно, когда виртуальная машина участвует в обработке трафика и является промежуточным узлом сети (например, маршрутизатором, файерволом или VPN-шлюзом).

## Использование групп безопасности {params[number=1.2;position=prefix;anchor=vnet-traffic-limiting-secgroups]}

Группы безопасности назначаются на порты инстансов и ограничивают трафик в виртуальных сетях. Эти группы содержат правила обработки входящего и исходящего трафика и работают по принципу «все, что не разрешено, запрещено».

При создании сущностей в личном кабинете для каждого порта назначается группа безопасности. Это обеспечивает безопасность трафика внутри платформы.

Автоматически назначается группа безопасности для следующих портов:

- Порты виртуальных машин — группа безопасности по умолчанию.
- Служебные порты (например, для маршрутизатора или балансировщика нагрузки) — группа безопасности по умолчанию.
- Инстансы PaaS-сервисов — специальные группы безопасности, которые создаются автоматически.

Для портов виртуальных машин, включая инстансы PaaS-сервисов, можно назначить несколько групп безопасности. Вы можете использовать другие преднастроенные группы или создать свои группы.

OpenStack CLI и Terraform предоставляют более широкие возможности управления портами: вы можете назначить свои группы безопасности на любые порты или создать и использовать порт вообще без группы безопасности.

## Группа безопасности default {params[number=1.3;position=prefix;anchor=vnet-traffic-limiting-default-sg]}

По умолчанию в проекте доступна только группа безопасности `default`. Эта группа разрешает следующий трафик:

- Весь входящий трафик с других портов, у которых настроена такая же группа безопасности. Это правило обеспечивает обмен данными между сущностями внутри VK Cloud.
- Весь исходящий трафик.

Например, к ВМ с этой группой безопасности вы можете подключиться из VK Cloud, в том числе через VNC-консоль или с другой ВМ внутри облака, у которой также подключена группа `default`. Но вы не сможете подключиться к ней по SSH, даже если она подключена к внешней сети и имеет публичный IP-адрес.

Группа `default` доступна в личном кабинете, через OpenStack CLI и Terraform.

## Преднастроенные группы безопасности {params[number=1.4;position=prefix;anchor=vnet-traffic-limiting-preset-sg]}

В личном кабинете вы можете использовать преднастроенные группы безопасности со следующими правилами:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя группы</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Правило</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**ssh**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешает SSH-трафик</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешен входящий трафик с любых IP-адресов на TCP-порт `22`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**ssh+www**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешает SSH- и HTTP(S)-трафик</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешен входящий трафик с любых IP-адресов на TCP-порты:

- `22`
- `80`
- `443`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**rdp**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешает RDP-трафик</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешен входящий трафик с любых IP-адресов на TCP-порт `3389`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**rdp+www**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешает RDP- и HTTP(S)-трафик</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешен входящий трафик с любых IP-адресов на TCP-порты:

- `3389`
- `80`
- `443`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**all** (**Все разрешено**)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешает весь трафик</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Разрешен любой входящий трафик с любых IP-адресов</p></td>
</tr>
</tbody>
</table>

Чтобы использовать преднастроенную группу безопасности, [создайте ВМ](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) с этой группой. После этого группа появится в проекте и будет доступна даже после удаления ВМ.

Преднастроенные группы безопасности, которые можно назначить ВМ, зависят от образа OC:

- Для ВМ с OC Linux доступны группы: **ssh**, **ssh+www**, **all** (**Все разрешено**).
- Для ВМ с OC Windows доступны группы: **rdp**, **rdp+www**, **all** (**Все разрешено**).

<info>


При работе через OpenStack CLI и Terraform преднастроенных групп нет. Вы можете создать группы с такими же правилами и использовать их.

</info>

## Пользовательские группы безопасности {params[number=1.5;position=prefix;anchor=vnet-traffic-limiting-custom-sg]}

Вы можете создавать любые другие ограничения трафика. Для этого [создайте](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-add) группы безопасности с определенными правилами и [назначьте](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-instance-add-sg) их на порты инстансов.

Для корректной работы пользовательских групп безопасности:

- Либо настройте для них не только входящие, но и исходящие правила.
- Либо используйте их в комбинации с группой безопасности по умолчанию, разрешающей любой исходящий трафик.

Управление пользовательскими группами безопасности доступно в личном кабинете, через OpenStack CLI или Terraform.

В личном кабинете нельзя создать группы с такими же названиями, как у [преднастроенных групп](#vnet-traffic-limiting-preset-sg). Вы можете добавить эти группы в проект только через создание ВМ. Через OpenStack CLI и Terraform таких ограничений нет: вы можете создать группы безопасности с такими названиями и использовать их в проекте.