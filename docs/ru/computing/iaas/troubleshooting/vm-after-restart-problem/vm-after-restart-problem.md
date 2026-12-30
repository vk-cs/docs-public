# Пропала сеть после перезагрузки ВМ {params[number=1;position=prefix;anchor=iaas-vm-after-restart-problem]}

Пропал доступ к сети после перезагрузки виртуальной машины.

Ошибка может быть вызвана различными причинами.

### Решение {params[anchor=iaas-vm-after-restart-problem-decision]}

[Проверьте](../../../../computing/iaas/how-to-guides/interface-settings-check#iaas-interface-settings-check-access) настройки сетевого интерфейса внутри ОС (файлы конфигурации `netplan` или `ifcfg`). Возможно, интерфейс не получает IP-адрес по DHCP или изменилось имя интерфейса.

В аварийных ситуациях и при отсутствии подключения к виртуальной машине по сети используйте [VNC-консоль](../../../../computing/iaas/instructions/vm/vm-console#iaas-vm-console).
