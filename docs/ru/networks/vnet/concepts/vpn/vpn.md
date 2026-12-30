# VPN {params[number=1;position=prefix;anchor=vnet-vpn]}

VPN (виртуальная частная сеть) — технология, которая позволяет обеспечить одно или несколько защищенных сетевых соединений поверх других сетей.

В зависимости от применяемых протоколов VPN может:

- соединять разные типы конечных точек (узел-узел, узел-сеть, сеть-сеть);
- иметь разный уровень защищенности данных;
- использоваться для разных целей (доступ пользователя к корпоративным сетям, объединение удаленных сетей в одну инфраструктуру и т.д.).

В VK Cloud сервис VPN (VPNaaS) позволяет создать защищенный туннель связи между одной или несколькими подсетями VK Cloud и подсетями удаленной инфраструктуры клиента (on-premises) для решения следующих задач:

- Подключить сеть компании к сети VK Cloud, чтобы иметь доступ к облачной инфраструктуре.
- Организовать защищенный канал для управления инфраструктурой VK Cloud (например, для использования telnet совместно с виртуальными машинами).

Сервис VPN в VK Cloud реализован на базе [StrongSwan](https://www.strongswan.org) с использованием стека IPsec и IKEv1, IKEv2. Поддерживаются следующие параметры:

- Режимы работы: IKEv1, IKEv2 (рекомендуется).
- Аутентификация: Pre-Shared Key (PSK).
- Группы Диффи-Хеллмана: modp1024 (Group 2), modp1536 (Group 5), modp2048 (Group 14).
- Алгоритмы шифрования: AES-128, AES-192, AES-256, 3DES.
- Хэширование: SHA1, SHA256.
- Время жизни SA: 3600 секунд (по умолчанию).

VPN-сервис доступен в обеих [SDN](../../../../networks/vnet/concepts/sdn#vnet-sdn) (Software Defined Network), используемых в VK Cloud:

- SDN Neutron: VPN можно подключить только к [стандартному маршрутизатору](../../../../networks/vnet/concepts/router#vnet-router-standard).
- SDN Sprut: VPN можно подключить только к [продвинутому маршрутизатору](../../../../networks/vnet/concepts/router#vnet-router-advanced).

В SDN Sprut между облаком и удаленной инфраструктурой можно построить VPN поверх интернет-соединения или поверх [Direct Connect](../../../../networks/directconnect). VPN поверх Direct Connect не требует доступа в интернет из удаленной инфраструктуры и обеспечивает наиболее стабильную связь.

Подробнее о настройке VPN:

- [Управление VPN-туннелями в SDN Sprut и SDN Neutron](../../../../networks/vnet/instructions/vpn#vnet-vpn).
- [Пример создания VPN-туннеля в SDN Sprut](../../../../networks/vnet/how-to-guides/onpremise-connect/dc-advanced-router#vnet-dc-advanced-router).
  
- [Пример создания VPN-туннеля в SDN Neutron](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel).