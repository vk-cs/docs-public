# Не настроен интерфейс ВМ {params[number=1;position=prefix;anchor=iaas-restored-vm-no-interface]}

У ВМ, восстановленной из резервной копии, не настроены интерфейсы.

### Решение {params[anchor=iaas-restored-vm-no-interface-decision]}

После восстановления из резервной копии [проверьте и при необходимости скорректируйте](../../../../computing/iaas/troubleshooting/linux-vm-network#iaas-linux-vm-network-settings-check) настройки интерфейсов в операционной системе ВМ. Настройки внутреннего и внешнего адресов ВМ должны соответствовать настройкам в [личном кабинете](https://msk.cloud.vk.ru/app/).

<info>


Используйте [Floating IP-адреса](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) для подключения всех ВМ, которые должны иметь внешний IP. Если ВМ будет удалена или ее нужно будет пересоздать, Floating IP-адрес останется в проекте и его можно будет назначить восстановленной ВМ.

</info>