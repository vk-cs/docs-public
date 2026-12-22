# Типы сетей {params[number=1;position=prefix;anchor=vnet-net-types]}

Сервис Cloud Networks позволяет работать с несколькими типами сетей.

## Стандартная сеть {params[number=1.1;position=prefix;anchor=vnet-net-types-standard-net]}

_Стандартная сеть_ предоставляет доступ к подсетям с приватными IP-адресами и существует в рамках одного проекта.

[Управлять](../../../../networks/vnet/instructions#vnet-instructions) стандартной сетью, ее подсетями и портами можно через личный кабинет, OpenStack CLI или Terraform.

## Общая сеть {params[number=1.2;position=prefix;anchor=vnet-net-types-shared-net]}

_Общая сеть_ (shared network) тоже предоставляет доступ к подсетям с приватными IP-адресами, но существует в рамках нескольких проектов.

Чтобы создать общую сеть, нужно сначала в одном проекте создать стандартную сеть, а затем поделиться ею с другими проектами. Возможность поделиться сетью есть только у пользователя с [ролью](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) владельца проекта (далее — _владелец сети_).

Владелец сети может делиться сетью с другими проектами в пределах одной [SDN](../../../../networks/vnet/concepts/sdn#vnet-sdn):

- по [уникальному идентификатору (PID)](../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view) с теми проектами, где он тоже владелец.
- по ID проекта в OpenStack ([Project ID](../../../../tools-for-using-services/api/rest-api/endpoints#rest-api-endpoints-get-project-id) с любыми другими проектами.

Пользователь проекта, с которым поделились сетью (далее — _пользователь сети_), получит сообщение и может принять или отклонить приглашение в общую сеть. Решение пользователя распространяется на весь проект: если один пользователь отклонил предложение вступить в сеть, сеть будет недоступна для всего проекта.

Пользователи сети не могут управлять подсетями в ней, но могут создавать ресурсы, подключать сервисы и управлять портами в своем проекте. При подключении некоторых ресурсов, например, балансировщиков или продвинутых маршрутизаторов, будут созданы сервисные порты, которые принадлежат проекту владельца сети и не видны пользователям сети. Владелец общей сети не может управлять такими портами, они подключаются или отключаются только при подключении или отключении сервиса. Чтобы удалить порт, занятый балансировщиком связанного проекта, нужно удалить балансировщик в связанном проекте.

Отключить проект от сети может только владелец сети. Перед отключением пользователю сети необходимо удалить все ВМ и [PaaS-сервисы](../../../../start/concepts/architecture#architecture) проекта, размещенные в общей сети. Также рекомендуется удалить все подключенные к общей сети файловые хранилища, балансировщики и продвинутые маршрутизаторы проекта. Иначе сетевая связность между ними и сетью останется, когда сеть будет отключена.

Удалить общую сеть может только владелец сети. Перед удалением необходимо отключить все порты, в том числе сервисные, которые видит только владелец сети. Чтобы отключить сервисные порты, пользователям сети нужно удалить подключенные к ним сервисы в своих проектах.

Матрица доступа к общим сетям:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Действие</th>
<th class="tableblock halign-left valign-top">Владелец сети</th>
<th class="tableblock halign-left valign-top">Пользователь сети</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Просмотр сети</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Редактирование сети</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Недоступно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предоставление доступа другим проектам к сети</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Недоступно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отключение проекта от сети</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно. Если в проекте есть добавленные порты ВМ или [PaaS-сервисы](../../../../start/concepts/architecture#architecture), появится сообщение об ошибке. Удалите все занятые порты.

Если в проекте есть файловые хранилища, балансировщики или продвинутые маршрутизаторы, отключение будет выполнено. При этом сервисы останутся подключенными к сети, то есть сетевая связность между проектами сохранится. Рекомендуется удалить все файловые хранилища, балансировщики и продвинутые маршрутизаторы из отключаемой сети</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Недоступно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление сети</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно. Если в сети есть занятые порты (как владельца, так и пользователя сети), появится сообщение об ошибке. Необходимо удалить все занятые порты, в том числе сервисные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Недоступно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Просмотр подсетей</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание, редактирование, удаление подсетей</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Недоступно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Просмотр портов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно. Видны все порты, направленные во все проекты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно. Видны все порты проекта. Не видны сервисные порты, которые создаются для файловых хранилищ, балансировщиков и продвинутых маршрутизаторов, так как они принадлежат проекту владельца сети</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Создание портов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Редактирование портов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Недоступно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удаление портов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно удаление только портов в своем проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступно удаление только портов в своем проекте</p></td>
</tr>
</tbody>
</table>

## Внешняя сеть {params[number=1.3;position=prefix;anchor=vnet-net-types-external-net]}

_Внешняя сеть_ (`ext-net`, `internet`) предоставляет доступ к подсетям с публичными IP-адресами. Такая сеть существует во всех проектах и используется для предоставления доступа из интернета к сервисам. Подробнее в разделе [Сетевая адресация и доступ в интернет](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet).


<info>


Во внешних сетях выделяются только IP-адреса с префиксом `/32`.

</info>

Изменять или удалять подсети такой сети нельзя. Доступны следующие операции из личного кабинета, OpenStack CLI или Terraform:

- назначение этой сети виртуальной машине;
- назначение этой сети в качестве внешней для маршрутизатора.

## Сервисная сеть {params[number=1.4;position=prefix;anchor=vnet-net-types-service-net]}

_Сервисная сеть_ обеспечивает сетевую связность между ВМ и внутренними ресурсами VK Cloud. Например, используя сервисную сеть, можно с ВМ без доступа в интернет [подключиться](../../../../networks/vnet/how-to-guides/s3-service-net#vnet-s3-service-net) к бакетам VK Object Storage.

Сервисная сеть не обеспечивает доступ ВМ в интернет или к другой ВМ.

Чтобы добавить сервисную сеть в свой проект, обратитесь в [техническую поддержку](/ru/contacts).