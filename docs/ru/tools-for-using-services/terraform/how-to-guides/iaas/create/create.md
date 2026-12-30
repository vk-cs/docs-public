# Создание ВМ {params[number=1;position=prefix;anchor=terraform-iaas-create]}

С помощью Terraform можно создавать виртуальные машины. В качестве примера будет создана ВМ, доступная из внешней сети. Для доступа к ВМ будет использоваться уже существующая в проекте пара SSH-ключей.

Будет рассмотрено два варианта конфигурации ВМ: без дополнительных настроек и с подключенным дополнительным диском.

Полное описание параметров — в [документации провайдера Terraform](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-iaas-create-prepare]}

1. Проверьте [квоты](../../../../account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits). Убедитесь, что в выбранном [регионе](../../../../account/concepts/regions#tools-account-concepts-regions) достаточно ресурсов для создания ВМ. Для разных регионов могут быть настроены разные квоты.

   При необходимости [увеличьте](../../../../account/instructions/project-settings/quotas#project-increase-quota) квоты.

1. [Установите Terraform и настройте провайдер](../../../quick-start#terraform-quick-start), если этого еще не сделано.

   Поместите настройки провайдера в файл конфигурации Terraform `provider.tf`.

1. Убедитесь, что клиент OpenStack [установлен](../../../../cli/openstack-cli#tools-cli-openstack), и [пройдите аутентификацию](../../../../cli/openstack-cli#openstack-authorize) в проекте.
1. Создайте файл конфигурации Terraform `variables.tf` с переменными:

   ```hcl
   variable "compute_flavor" {
     type = string
     default = "STD2-2-4"
   }

   variable "key_pair_name" {
     type = string
     default = "keypair-terraform"
   }

   variable "availability_zone_name" {
     type = string
     default = "MS1"
   }
   ```
   

   В этом файле объявляются следующие переменные:

   - `compute_flavor`: имя шаблона конфигурации виртуальной машины;
   - `key_pair_name`: имя ключевой пары, которая будет использоваться для подключения к виртуальной машине по SSH;
   - `availability_zone_name`: имя зоны доступности, где будет размещена виртуальная машина.

   При необходимости скорректируйте значения переменных, уточнив их допустимые значения:

   <tabs>
   <tablist>
   <tab>compute_flavor</tab>
   <tab>key_pair_name</tab>
   <tab>availability_zone_name</tab>
   </tablist>
   <tabpanel>
   
   

   C помощью OpenStack CLI:

   ```console
   openstack flavor list
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   Воспользуйтесь одним из способов:

    - Через личный кабинет:

      1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
      1. Нажмите на имя пользователя в шапке страницы.
      1. Из выпадающего списка выберите **Ключевые пары**.

        Откроется вкладка **Ключевые пары** страницы **Информация об аккаунте**.

        Имена ключевых пар отображаются под заголовком **Имя ключа**.

    - С помощью OpenStack CLI:

      1. Выполните команду:

        ```console
        openstack keypair list
        ```

      1. Скопируйте имя нужной ключевой пары из списка.

   
   
   </tabpanel>
   <tabpanel>
   
   

   В статье о [зонах доступности](../../../../../start/concepts/architecture#architecture-az).

   
   
   </tabpanel>
   </tabs>

## 1. Создайте файл с описанием базовой сетевой инфраструктуры {params[number=1.2;position=prefix;anchor=terraform-iaas-create-net-file]}

1. [Создайте файл](../../vnet/network#terraform-network) `network.tf`.

   В файле описаны ресурсы виртуальной сети, в которой будет работать ВМ.

1. Убедитесь, что в `network.tf` присутствуют следующие ресурсы:

   - `vkcs_networking_network`,
   - `vkcs_networking_subnet`,
   - `vkcs_networking_router`,
   - `vkcs_networking_router_interface`.

## 2. (Опционально) Создайте группы безопасности {params[number=1.3;position=prefix;anchor=terraform-iaas-create-secgroup-file]}

Для подключения к ВМ по SSH назначьте ей [преднастроенную группу безопасности](../../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) `ssh`. Эта группа есть в проекте, если ранее создавались ВМ на ОС Linux с доступом по SSH.

Если в проекте нет группы безопасности `ssh`, опишите ее в конфигурационном файле: [создайте файл](../../vnet/secgroups#terraform-secgroups) `secgroup.tf` и добавьте в него описание группы безопасности `ssh` с правилами прохождения трафика.

## 3. Создайте файл с описанием ВМ {params[number=1.4;position=prefix;anchor=terraform-iaas-create-vm-file]}

Создайте файл `main.tf`.

В зависимости от требуемого варианта конфигурации (ВМ без дополнительных настроек или ВМ с дополнительным диском), поместите в файл содержимое одной из вкладок ниже.

<tabs>
<tablist>
<tab>ВМ без дополнительных настроек</tab>
<tab>ВМ с дополнительным диском</tab>
</tablist>
<tabpanel>



В файле описаны:

- параметры ВМ;
- присваиваемые ВМ ресурсы, необходимые для доступа из внешней сети:

  - Floating IP-адрес;
  - пара SSH-ключей, которая будет использоваться для доступа;
  - группы безопасности: `default` и `ssh`.

```hcl
data "vkcs_compute_flavor" "compute" {
  name = var.compute_flavor
}

data "vkcs_images_image" "compute" {
  visibility = "public"
  default    = true
  properties = {
    mcs_os_distro  = "ubuntu"
    mcs_os_version = "24.04"
  }
}

data "vkcs_networking_secgroup" "default" {
  name = "default"
}

data "vkcs_networking_secgroup" "ssh" {
  name = "ssh"
}

resource "vkcs_compute_instance" "compute" {
  name                    = "compute-instance"
  flavor_id               = data.vkcs_compute_flavor.compute.id
  key_pair                = var.key_pair_name
  security_group_ids      = [data.vkcs_networking_secgroup.default.id, data.vkcs_networking_secgroup.ssh.id]
  availability_zone       = var.availability_zone_name

  block_device {
    uuid                  = data.vkcs_images_image.compute.id
    source_type           = "image"
    destination_type      = "volume"
    volume_type           = "ceph-ssd"
    volume_size           = 8
    boot_index            = 0
    delete_on_termination = true
  }

  network {
    uuid = vkcs_networking_network.example.id
  }

  depends_on = [
    vkcs_networking_network.example,
    vkcs_networking_subnet.example
  ]
}

resource "vkcs_networking_floatingip" "fip" {
  pool = data.vkcs_networking_network.extnet.name
}

resource "vkcs_compute_floatingip_associate" "fip" {
  floating_ip = vkcs_networking_floatingip.fip.address
  instance_id = vkcs_compute_instance.compute.id
}

output "instance_fip" {
  value = vkcs_networking_floatingip.fip.address
}
```

</tabpanel>
<tabpanel>



В файле описаны:

- параметры ВМ;
- присваиваемые ВМ ресурсы, необходимые для доступа из внешней сети:

  - Floating IP-адрес;
  - пара SSH-ключей, которая будет использоваться для доступа;
  - группы безопасности: `default` и `ssh`;

- дополнительное блочное устройство размером 50 ГБ;
- синтетический ресурс `vkcs_compute_volume_attach` для подключения блочного устройства к ВМ.

```hcl
data "vkcs_compute_flavor" "compute" {
  name = var.compute_flavor
}

data "vkcs_images_image" "compute" {
  visibility = "public"
  default    = true
  properties = {
    mcs_os_distro  = "ubuntu"
    mcs_os_version = "24.04"
  }
}

data "vkcs_networking_secgroup" "default" {
  name = "default"
}

data "vkcs_networking_secgroup" "ssh" {
  name = "ssh"
}

resource "vkcs_compute_instance" "compute" {
  name                    = "compute-instance"
  flavor_id               = data.vkcs_compute_flavor.compute.id
  key_pair                = var.key_pair_name
  security_group_ids      = [data.vkcs_networking_secgroup.default.id, data.vkcs_networking_secgroup.ssh.id]
  availability_zone       = var.availability_zone_name

  block_device {
    uuid                  = data.vkcs_images_image.compute.id
    source_type           = "image"
    destination_type      = "volume"
    volume_type           = "ceph-ssd"
    volume_size           = 8
    boot_index            = 0
    delete_on_termination = true
  }

  network {
    uuid = vkcs_networking_network.example.id
  }

  depends_on = [
    vkcs_networking_network.example,
    vkcs_networking_subnet.example
  ]
}

resource "vkcs_blockstorage_volume" "compute-volume" {
  name                  = "myVolume"
  description           = "Additional volume for my app"
  size                  = 50
  availability_zone     = var.availability_zone_name
  volume_type           = "ceph-ssd"
}

resource "vkcs_compute_volume_attach" "compute-volume-attached" {
  instance_id = vkcs_compute_instance.compute.id
  volume_id   = vkcs_blockstorage_volume.compute-volume.id
  }

resource "vkcs_networking_floatingip" "fip" {
  pool = data.vkcs_networking_network.extnet.name
}

resource "vkcs_compute_floatingip_associate" "fip" {
  floating_ip = vkcs_networking_floatingip.fip.address
  instance_id = vkcs_compute_instance.compute.id
}

output "instance_fip" {
  value = vkcs_networking_floatingip.fip.address
}
```

</tabpanel>
</tabs>

Описание параметров приводится в [документации провайдера Terraform](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources).

## 4. (Опционально) Включите конфигурационный диск {params[number=1.5;position=prefix;anchor=terraform-iaas-create-config-drive]}

Чтобы использовать конфигурационный диск для настройки сетевых параметров, а также передачи метаданных и пользовательских скриптов на ВМ, включите опцию `config_drive`.

Это позволит настраивать работу ВМ в сетях, где отсутствует DHCP-сервер, или если виртуальная машина подключается к [внешней сети](../../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net).

В файле `main.tf` в описании ресурса `vkcs_compute_instance` добавьте параметр `config_drive = true`. Пример:

```hcl
resource "vkcs_compute_instance" "compute" {
  name                    = "compute-instance"
  flavor_id               = data.vkcs_compute_flavor.compute.id
  key_pair                = var.key_pair_name
  security_group_ids      = [data.vkcs_networking_secgroup.default.id, data.vkcs_networking_secgroup.ssh.id]
  availability_zone       = var.availability_zone_name
  config_drive            = true

  block_device {
    uuid                  = data.vkcs_images_image.compute.id
    source_type           = "image"
    destination_type      = "volume"
    volume_type           = "ceph-ssd"
    volume_size           = 8
    boot_index            = 0
    delete_on_termination = true
  }

  network {
    uuid = vkcs_networking_network.example.id
  }

  depends_on = [
    vkcs_networking_network.example,
    vkcs_networking_subnet.example
  ]
}
```

## 5. (Опционально) Настройте мониторинг на ВМ {params[number=1.6;position=prefix;anchor=terraform-iaas-create-monitoring]}

Это позволит при создании ВМ автоматически включить передачу ее метрик в сервис Cloud Monitoring.

<info>


Мониторинг невозможно подключить для ВМ, недоступных из внешней сети.

</info>

1. Укажите в файле `provider.tf` версию провайдера 0.9.0 или выше. Пример:

   ```hcl
   terraform {
     required_providers {
       vkcs = {
         source = "vk-cs/vkcs"
         version = "0.9.0"
       }
     }
   }
   ```

1. Создайте файл `monitoring.tf` и поместите в него содержимое:

   ```hcl
   resource "vkcs_cloud_monitoring" "basic" {
     image_id = data.vkcs_images_image.compute.id
   }
   ```

1. Добавьте блок `cloud_monitoring` в описание ресурса `vkcs_compute_instance` в файле `main.tf`. Пример:

   ```hcl
   resource "vkcs_compute_instance" "compute" {
     name                    = "compute-instance"
     flavor_id               = data.vkcs_compute_flavor.compute.id
     key_pair                = var.key_pair_name
     security_group_ids      = [data.vkcs_networking_secgroup.default.id, data.vkcs_networking_secgroup.ssh.id]
     availability_zone       = var.availability_zone_name

     block_device {
       uuid                  = data.vkcs_images_image.compute.id
       source_type           = "image"
       destination_type      = "volume"
       volume_type           = "ceph-ssd"
       volume_size           = 8
       boot_index            = 0
       delete_on_termination = true
     }

     network {
       uuid = vkcs_networking_network.example.id
     }

     cloud_monitoring {
       service_user_id = vkcs_cloud_monitoring.basic.service_user_id
       script          = vkcs_cloud_monitoring.basic.script
     }

     depends_on = [
       vkcs_networking_network.example,
       vkcs_networking_subnet.example
     ]
   }
   ```

Описание параметров подключения к сервису Cloud Monitoring приводится в [документации провайдера Terraform](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/compute_instance.md).

## 6. Создайте ресурсы при помощи Terraform {params[number=1.7;position=prefix;anchor=terraform-iaas-create-resource]}

1. Поместите в одну директорию все файлы конфигурации Terraform:

   - `provider.tf`,
   - `variables.tf`,
   - `network.tf`,
   - `main.tf`,
   - `secgroup.tf`,
   - `monitoring.tf`.

1. Перейдите в эту директорию.
1. Выполните команду:

   ```console
   terraform init
   ```

1. Выполните команду:

   ```console
   terraform apply
   ```

   При запросе подтверждения введите `yes`.

1. Дождитесь завершения операции.

После завершения создания ресурсов в выводе Terraform `instance_fip` будет показан Floating IP-адрес, назначенный ВМ.

## 7. Проверьте работоспособность примера {params[number=1.8;position=prefix;anchor=terraform-iaas-create-check]}

[Подключитесь по SSH](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) к виртуальной машине `compute-instance`.

Для подключения используйте:

- IP-адрес из вывода `instance_fip`;
- приватный SSH-ключ из пары ключей с именем `keypair-terraform`.

Если пример отработал успешно, в консоли будет показан типовой вывод Ubuntu:

```console
Welcome to Ubuntu 22.04.1 LTS (GNU/Linux 5.15.0-46-generic x86_64)

* Documentation: https://help.ubuntu.com
* Management: https://landscape.canonical.com
* Support: https://ubuntu.com/advantage

System information as of Wed May 10 18:05:44 UTC 2023

System load: 0.0078125 Processes: 98
Usage of /: 35.2% of 7.42GB Users logged in: 0
Memory usage: 9% IPv4 address for ens3: 192.168.199.20
Swap usage: 0%
...
```

## Удалите неиспользуемые ресурсы {params[number=1.9;position=prefix;anchor=terraform-iaas-create-delete]}

Некоторые объекты, созданные в этом сценарии, потребляют ресурсы. Если они вам больше не нужны, удалите их:

1. Перейдите в директорию с файлами конфигурации Terraform.
1. Выполните команду:

   ```console
   terraform destroy
   ```

   При запросе подтверждения введите `yes`.

1. Дождитесь завершения операции.
