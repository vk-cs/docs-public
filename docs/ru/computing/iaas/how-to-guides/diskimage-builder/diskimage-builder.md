# Создание образа с помощью diskimage-builder {params[number=1;position=prefix;anchor=iaas-diskimage-builder]}

Список поддерживаемых образов доступен в [официальной документации](https://docs.openstack.org/diskimage-builder/latest/user_guide/supported_distros.html) утилиты `diskimage-builder`.

В качестве примера рассматривается создание и настройка образа ВМ с ОС openSUSE Leap 15.6. Все действия выполняются на локальном компьютере с ОС Ubuntu.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=iaas-diskimage-builder-preparatory-steps]}

1. Освободите на вашем компьютере не менее 3 ГБ дискового пространства.
1. Подключите компьютер к сети с доступом в интернет.

## 1. Установите необходимое ПО {params[number=1.2;position=prefix;anchor=iaas-diskimage-builder-install-software]}

1. Настройте поддержку Python-библиотек:

   ```console
   sudo apt update
   sudo apt -y install python3-pip curl
   ```

1. Установите пакет `qemu-utils`, который предоставляет утилиты [QEMU](https://www.qemu.org/):

   ```console
   sudo apt install qemu-utils
   ```

1. Установите приложение `virtualenv` для создания виртуального окружения Python, как описано в [официальной документации](https://virtualenv.pypa.io/en/latest/installation.html).
1. Узнайте версию Python, установленную на вашем компьютере:

   ```console
   python3 --version
   ```

1. Создайте и активируйте виртуальное окружение Python, последовательно выполнив команды:

   ```console
   virtualenv -p python<ВЕРСИЯ_PYTHON> venv_py<ВЕРСИЯ_PYTHON>
   source venv_py<ВЕРСИЯ_PYTHON>/bin/activate
   ```

1. Установите утилиту `diskimage-builder`:

   ```console
   pip install git+https://opendev.org/openstack/diskimage-builder.git
   ```

## 2. Соберите образ ВМ с ОС openSUSE Leap {params[number=1.3;position=prefix;anchor=iaas-diskimage-builder-image-build]}

Выполните команду:

```console
DIB_RELEASE=15.6 disk-image-create -t raw -o opensuse-15.6.raw vm opensuse
```

Будет создан файл `opensuse-15.6.raw` с образом ВМ в формате RAW.

<info>


Чтобы собрать образ ВМ с желаемыми свойствами, используйте дополнительные аргументы команды `disk-image-create`. Подробнее в [официальной документации](https://docs.openstack.org/diskimage-builder/latest/user_guide/building_an_image.html).

</info>

## 3. Загрузите образ в VK Cloud {params[number=1.4;position=prefix;anchor=iaas-diskimage-builder-image-upload]}

1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в вашем проекте VK Cloud.
1. Загрузите образ `opensuse-15.6.raw` в VK Cloud под именем `Opensuse`:

   ```console
   openstack image create \
       --progress \
       --private \
       --container-format bare \
       --disk-format raw \
       --file opensuse-15.6.raw \
       --property store=s3 \
       --property hw_qemu_guest_agent=True \
       --property os_require_quiesce=yes \
       --property mcs_name='Opensuse' \
       Opensuse
   ```

   Здесь аргументы вида `--property <КЛЮЧ>=<ЗНАЧЕНИЕ>` используются для присвоения образу {[метатегов](../../../../computing/iaas/instructions/images/image-metadata#iaas-image-metadata).

## 4. Проверьте успешность загрузки образа {params[number=1.5;position=prefix;anchor=iaas-diskimage-builder-download-success]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления** → **Образы**.
1. Убедитесь, что в списке есть образ с именем `Opensuse`.

## Удалите неиспользуемые ресурсы {params[number=1.6;position=prefix;anchor=iaas-diskimage-builder-image-delete]}

Если загруженный образ вам больше не нужен, [удалите его](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-delete).
