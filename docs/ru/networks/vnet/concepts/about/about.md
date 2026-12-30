# О сервисе {params[number=1;position=prefix;anchor=vnet-about]}

Сервис Cloud Networks обеспечивает сетевое взаимодействие в рамках выбранных [проекта](../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) и [региона](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) VK Cloud:

- Создание сетей и подсетей. Подсети используют приватные IP-адреса, которые не маршрутизируются в интернете.

- Подключение к сетям и подсетям сервисов VK Cloud.

  К сети подключаются как части отдельного сервиса (например, узлы кластера баз данных), так и сервисы целиком (например, кластер баз данных может взаимодействовать с виртуальной машиной).

  Например, поверх созданных сетей и подсетей работает [сервис DNS](../../../../networks/dns#dns).
  

- Возможность настраивать поверх сетей и подсетей:

  - [Маршрутизаторы](../../../../networks/vnet/concepts/router#vnet-router) для связи подсетей между собой.

    С их помощью можно связать как только подсети VK Cloud, так и подсети VK Cloud с подсетями на удаленной площадке.

  - [Балансировщики нагрузки](../../../../networks/balancing/concepts/about#balancing-load-balancer) для распределения входящего трафика по нескольким экземплярам сервисов VK Cloud.
  - [Группы безопасности](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) с правилами для ограничения трафика к определенным сервисам VK Cloud.
  - [VPN](../../../../networks/vnet/concepts/vpn#vnet-vpn) для связи подсетей VK Cloud с клиентскими подсетями.

## Что дальше {params[number=1.1;position=prefix;anchor=vnet-about-next]}

- [Познакомьтесь с SDN](../../../../networks/vnet/concepts/sdn#vnet-sdn) сервиса.
- [Познакомьтесь с принципами сетевой адресации и организации доступа в интернет](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet).