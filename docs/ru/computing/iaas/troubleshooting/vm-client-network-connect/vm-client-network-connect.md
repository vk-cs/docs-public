# ВМ не видит внешнюю сеть {params[number=1;position=prefix;anchor=iaas-vm-client-network-connect]}

Проблемы подключения виртуальной машины к внешней сети могут быть связаны с отсутствием сетевой связанности (VPN) между виртуальной сетью VK Cloud и внешней сетью.

### Решение {params[anchor=iaas-vm-client-network-connect-decision]}

Создайте VPN-туннель между виртуальной сетью VK Cloud и внешней сетью. 

Для организации VPN-туннеля между облаком и небольшой удаленной сетью воспользуйтесь [инструкцией](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel). Либо посмотрите другие [варианты подключения](../../../../networks/vnet/concepts/onpremise-connect#vnet-onpremise-connect) к удаленной инфраструктуре. 

Выбор варианта подключения зависит от SDN проекта, доступа к интернету из удаленной инфраструктуры и требований к отказоустойчивости соединения.