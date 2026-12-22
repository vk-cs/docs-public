# Миграция ВМ Hyper-V в VK Cloud {params[number=1;position=prefix;anchor=migration-migrate-hyperv]}

## 1. Проверьте возможность миграции {params[number=1.1;position=prefix;anchor=migration-migrate-hyperv-check]}

Виртуальная машина Hyper-V должна соответствовать следующим требованиям:

- операционная система ВМ имеет 64-битную архитектуру;
- текущий пользователь обладает правами администратора;
- к ВМ подключен хотя бы один диск;
- ВМ использует эмуляцию BIOS.

<info>


Для миграции ВМ с эмуляцией UEFI используйте [Хайстекс](../migrate-hstx-mr) или перенесите данные на новую виртуальную машину Hyper-V, с эмуляцией BIOS.

</info>

## 2. Подготовьте ВМ к миграции {params[number=1.2;position=prefix;anchor=migration-migrate-hyperv-vm-prepare]}

<tabs>
<tablist>
<tab>Linux</tab>
<tab>Windows</tab>
</tablist>
<tabpanel>



1. [Проверьте](../check-virtio) наличие драйверов VirtIO в системе.
1. Проверьте наличие QEMU Guest Agent:

   ```console
   systemctl status qemu-guest-agent
   ```

   При необходимости [установите](https://pve.proxmox.com/wiki/Qemu-guest-agent) QEMU Guest Agent.

</tabpanel>
<tabpanel>



1. [Установите](https://github.com/virtio-win/virtio-win-pkg-scripts/blob/master/README.md) драйверы VirtIO.
1. [Установите](https://pve.proxmox.com/wiki/Qemu-guest-agent) QEMU Guest Agent.
1. Добавьте информацию о драйверах в реестр Windows:

   1. [Скачайте](http://migration.platform9.com.s3-us-west-1.amazonaws.com/virtio.reg) Virtio Registry File.
   1. Запустите файл и разрешите внести изменения в реестр.

</tabpanel>
</tabs>

## 3. Экспортируйте виртуальную машину {params[number=1.3;position=prefix;anchor=migration-migrate-hyperv-export]}

<tabs>
<tablist>
<tab>Диспетчер Hyper-V</tab>
<tab>PowerShell</tab>
</tablist>
<tabpanel>



1. Остановите виртуальную машину.
1. Запустите Диспетчер Hyper-V.
1. Нажмите правой кнопкой мыши на нужную виртуальную машину и выберите **Экспорт**.
1. Выберите, где расположить файлы ВМ, и нажмите кнопку **Экспорт**.

</tabpanel>
<tabpanel>



1. Остановите виртуальную машину.
1. Запустите PowerShell от имени администратора.
1. Выполните команду:

   ```shell
   Export-VM -Name <имя виртуальной машины> -Path <путь для экспорта файлов>
   ```

</tabpanel>
</tabs>

## 4. Импортируйте образ ВМ в VK Cloud {params[number=1.4;position=prefix;anchor=migration-migrate-hyperv-image-import]}

Для загрузки образа виртуальной машины используйте OpenStack CLI, чтобы избежать возможных ошибок при обработке веб-интерфейсом файлов большого размера.

1. Убедитесь, что клиент OpenStack [установлен](../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Конвертируйте](../../../computing/iaas/how-to-guides/packer#iaas-packer-convert-image) полученный в результате экспорта файл `.vhdx` в формат RAW.
1. Загрузите файл в существующий проект VK Cloud:

   ```console
   openstack image create --private --container-format bare --disk-format raw --property store=s3 --file <путь_к_файлу.raw> <название_образа>
   ```

   Если виртуальная машина должна поддерживать резервное копирование, загрузите файл `.raw` с указанием метаданных наличия гостевого агента:

   ```console
   openstack image create --private --container-format bare --disk-format raw --file <путь_к_файлу.raw> --property hw_qemu_guest_agent=yes --property store=s3 --property os_require_quiesce=yes <название_образа>
   ```

1. Проверьте загрузку образа в [личном кабинете](https://msk.cloud.vk.ru/app/) VK Cloud в разделе **Облачные вычисления → Образы** или через CLI:

   ```console
   openstack image list
   ```

   Образ должен появиться в списке и иметь статус `ACTIVE`.

<warn>


При создании ВМ из загруженного образа выбирайте размер диска больше на 25%, чем размер образа, поскольку он хранится в сжатом виде.

</warn>
