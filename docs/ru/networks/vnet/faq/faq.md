# Вопросы и ответы {params[number=1;position=prefix;anchor=vnet-faq]}

## Сети, подсети и порты {params[number=1.1;position=prefix;anchor=vnet-faq-nets-ports]}

<details>
<summary>Для чего используются подсети в моем облаке и к каким зонам доступности они относятся?</summary>


Для анализа подсетей обратитесь в [техническую поддержку](/ru/contacts).

В обращении сообщите:

- [PID проекта](../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
- [ID подсетей](../../../networks/vnet/instructions/net#vnet-net-view).
</details>

<details>
<summary>Будет ли IP-адрес шлюза доступен из другого проекта?</summary>


Будет, если вы используете [общие сети](../../../networks/vnet/concepts/net-types#vnet-net-types-shared-net). Для организации сетевой связности в целевом проекте [предоставьте доступ к нужной сети](../../../networks/vnet/instructions/shared-nets#vnet-shared-nets), а затем [настройте маршрутизацию](../../../networks/vnet/instructions/router#vnet-router-static-routs-manage) в обоих проектах.
</details>

<details>
<summary>Как перенести порт с одной ВМ на другую?</summary>


1. [Отключите](../../../networks/vnet/instructions/ports#vnet-ports-off) порт от первой виртуальной машины.
1. [Подключите](../../../networks/vnet/instructions/ports#vnet-ports-on) порт ко второй виртуальной машине.
</details>

<details>
<summary>Можно ли управлять продвинутым маршрутизатором через OpenStack CLI?</summary>


Нет, управление [продвинутым маршрутизатором](../concepts/router#vnet-router-advanced) через команды OpenStack CLI не поддерживается, так как это специализированный сервис VK Cloud. Для управления продвинутым маршрутизатором используйте [личный кабинет](../instructions/advanced-router#vnet-advanced-router) или [API](../../../tools-for-using-services/api/api-spec/network-api/neutron-sprut-api#api-spec-neutron-sprut).
</details>

<details>
<summary>Как обеспечить связность между виртуальными машинами в разных подсетях?</summary>


Маршрутизатор направляет трафик между подсетями, которые к нему подключены. Чтобы ВМ в разных подсетях обменивались трафиком, [подключите](../instructions/router#vnet-router-interfaces-manage) обе подсети к одному маршрутизатору.

Также убедитесь, что [группы безопасности](../concepts/traffic-limiting#vnet-traffic-limiting-secgroups) на портах ВМ разрешают нужный трафик.

Для связности между разными проектами [используйте](../instructions/shared-nets#vnet-shared-nets) общие сети.
</details>

## IP-адреса и доступ в интернет {params[number=1.2;position=prefix;anchor=vnet-faq-ip]}

<details>
<summary>Какие типы записей можно добавить в публичную DNS-зону?</summary>


VK Cloud поддерживает типы ресурсных записей: `A`, `AAAA`, `CNAME`, `MX`, `SRV`, `TXT`, `NS`, `SOA`, `PTR`. Для работы с записями воспользуйтесь [инструкцией](../../../networks/dns/instructions/publicdns/records#dns-records-add).

Запись `SOA` прописывается при создании DNS-зоны. Для управления `PTR`-записями обратитесь в [техническую поддержку](/ru/contacts).
</details>

<details>
<summary>Как управлять PTR-записями для IP-адреса?</summary>


Чтобы настроить обратный DNS-запрос с помощью PTR-записи, обратитесь в [техническую поддержку](/ru/contacts).

В обращении сообщите IP-адрес и соответствующее ему доменное имя.
</details>

<details>
<summary>Поддерживается ли IPv6?</summary>


Нет, в виртуальных сетях VK Cloud адресация IPv6 не поддерживается. Подсети, порты и Floating IP-адреса используют только IPv4.
</details>

<details>
<summary>Как сменить Floating IP-адрес ВМ?</summary>


1. [Отвяжите](../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-disassociate) текущий Floating IP-адрес от порта.
1. [Получите](../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-add) новый Floating IP-адрес.
</details>

<details>
<summary>Как привязать к ВМ несколько Floating IP-адресов?</summary>


Воспользуйтесь [инструкцией](../how-to-guides/multiple-floating-ip#vnet-multiple-floating-ip): создайте дополнительные порты в подсети, подключите их к ВМ и привяжите к каждому порту свой Floating IP-адрес.
</details>

<details>
<summary>Можно ли выбрать конкретный диапазон IP-адресов, если нет возможности разрешать сразу несколько IP-зон?</summary>


Выбор конкретного диапазона или подсети для публичного IP (Floating IP) в интерфейсе не предусмотрен. Адрес назначается случайным образом из доступного пула. Для реализации белых списков на вашей стороне используйте VPN-туннель или выделенное подключение, чтобы взаимодействовать через стабильный внутренний IP-адрес.
</details>

<details>
<summary>Как получить квоту на внешний IP-адрес?</summary>


По умолчанию в проекте нет доступных квот на внешние IP-адреса и их нельзя увеличить через [техническую поддержку](/ru/contacts).


Чтобы снять ограничение, обратитесь к менеджеру по почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru). После согласования деталей менеджер создаст запрос на увеличение квоты внешних IP-адресов. В дальнейшем вы сможете [увеличивать](../../../tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) квоты самостоятельно.
</details>

<details>
<summary>Как получить IP-адрес из утвержденного списка Минцифры?</summary>


VK Cloud не предоставляет IP-адреса из утвержденного списка Минцифры и не добавляет в него новые IP-адреса.

Если вам необходимо обеспечить доступность веб-сервиса для пользователей, рассмотрите альтернативный вариант — запуск сервиса в виде мини-приложения в MAX. Для размещения мини-приложений можно использовать инфраструктуру VK Cloud.

Подробнее о создании и подключении мини-приложений — в [документации MAX](https://dev.max.ru/docs/webapps/introduction).
</details>

<details>
<summary>Есть ли ограничения на доступ к публичным ресурсам с IP-адресов VK Cloud?</summary>


VK Cloud предоставляет стандартный доступ в интернет без блокировки публичных ресурсов.

Вы можете проверить это, [создав](../../../networks/vnet/quick-start#vnet-quick-start) ВМ с доступом в интернет.
</details>

<details>
<summary>Есть ли в VK Cloud облачный файервол для виртуальных машин?</summary>


Нет, для управления ограничениями входящего и исходящего сетевого трафика виртуальных машин в VK Cloud предназначены [группы безопасности](../concepts/traffic-limiting#vnet-traffic-limiting-secgroups). По умолчанию весь трафик запрещен, а правила задают исключения, которые разрешают трафик по выбранным параметрам. Чтобы настроить группы безопасности, воспользуйтесь [инструкцией](../instructions/secgroups#vnet-secgroups).

Группы безопасности не заменяют файервол внутри гостевой ОС виртуальной машины. При диагностике доступа [проверьте](../../../computing/iaas/troubleshooting/linux-vm-network#iaas-linux-vm-network-flavor-check) и группы безопасности, и правила файервола на самой ВМ.
</details>

<details>
<summary>Что делать, если внешний ресурс недоступен из сети VK Cloud?</summary>


VK Cloud не ограничивает доступ к публичным ресурсам. Однако для IP-адресов с территории Российской Федерации некоторые сервисы могут ограничивать доступ, например, к API или зеркалам. В таком случае получение внешнего IP-адреса недостаточно.

Для некоторых сценариев VK Cloud может предложить альтернативные варианты организации сетевого взаимодействия. Возможность их использования зависит от архитектуры вашего решения и необходимых ресурсов.

Чтобы подобрать подходящий вариант для вашего сценария, обратитесь к менеджеру по почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).
</details>

<details>
<summary>На ВМ в одной зоне доступности сервис работает стабильно, а на ВМ в другой зоне периодически растет число ошибок 5XX. Что делать?</summary>


[Обратитесь в техническую поддержку](/ru/contacts) для диагностики сетевых проблем. Обязательно приложите результаты трассировки (MTR) в момент возникновения проблемы (минимум 1000 пакетов) и точные временные метки инцидентов.
</details>

## VPN {params[number=1.3;position=prefix;anchor=vnet-faq-vpn]}

<details>
<summary>Какие есть особенности настройки VPN на Windows Server?</summary>


Для работы VPN (IPsec/IKEv2) на Windows Server настройте разрешающие правила:

1. В группах безопасности VK Cloud.
   
   [Добавьте](../../../networks/vnet/instructions/secgroups#vnet-secgroups-add-rule) правило для входящего трафика по протоколу UDP на порты 500 и 4500. В качестве источника укажите IP-адрес или диапазон адресов VPN-клиентов.

1. В Брандмауэре Windows на виртуальной машине.
   
   Создайте правила, разрешающие входящие подключения по UDP к портам 500 и 4500.
</details>
