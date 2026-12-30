# Не появляется сетевой интерфейс после переноса порта {params[number=1;position=prefix;anchor=vnet-port-transfer-problem]}

После переноса порта операционная система внутри ВМ не видит новый сетевой интерфейс. 

### Решение {params[anchor=vnet-port-transfer-problem-resolve]}

1. Попробуйте обновить аренду DHCP.
   ```console
   dhclient -v
   ```

1. [Перезагрузите](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) виртуальную машину.
