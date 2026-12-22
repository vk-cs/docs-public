# Не удается привязать Floating IP-адрес к порту {params[number=1;position=prefix;anchor=vnet-floating-ip-associate-problem]}

Floating IP-адрес добавлен в проект, но его не удается привязать к порту инстанса.

Floating IP-адреса принадлежат [внешним сетям](../../concepts/net-types#vnet-net-types-external-net), например `ext-net` или `internet`. Чтобы привязать Floating IP-адрес к порту, порт должен находиться в подсети, которая подключена к [маршрутизатору](../../concepts/router#vnet-router), а маршрутизатор — к той же внешней сети, к которой относится Floating IP-адрес.

Если маршрутизатор, к которому подключены подсети, не имеет доступа к внешней сети, привязать Floating IP-адрес к объектам в его подсетях не удастся.

## Решение {params[number=1.1;position=prefix;anchor=vnet-floating-ip-associate-problem-resolve]}

1. [Убедитесь](../../instructions/ports#vnet-ports-view), что порт находится в подсети, подключенной к маршрутизатору.
1. [Убедитесь](../../instructions/router#vnet-router-view), что этот маршрутизатор подключен к внешней сети, к которой относится нужный Floating IP-адрес. Если у маршрутизатора нет доступа к внешней сети, [отредактируйте](../../instructions/router#vnet-router-edit) маршрутизатор.
