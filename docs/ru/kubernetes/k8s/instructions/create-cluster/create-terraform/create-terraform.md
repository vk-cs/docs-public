# Создание кластера с помощью Terraform {params[number=1;position=prefix;anchor=k8s-create-terraform]}

Кластер Kubernetes можно создать не только через Terraform, но и через [личный кабинет VK Cloud](../create-webui#k8s-create-webui).

Готовые примеры конфигурационных файлов для создания разных кластеров [приведены](../../../../../tools-for-using-services/terraform/how-to-guides/k8s/create) в разделе Terraform.

<warn>


При создании кластера для него будет создан [сервисный балансировщик нагрузки](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types). При выборе [аддона](../../../concepts/addons-and-settings/addons#k8s-addons) NGINX Ingress Controller для него будет создан [стандартный балансировщик нагрузки](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types).

Использование балансировщиков [тарифицируется](../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

## Перед созданием кластера {params[number=1.1;position=prefix;anchor=k8s-create-terraform-prepare]}

1. Ознакомьтесь с доступными ресурсами и [квотами](../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) для [региона](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions), в котором планируется создать кластер. Для разных регионов могут быть настроены разные квоты.

   При необходимости [увеличьте](../../../../../tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) квоты.

1. Ознакомьтесь с [особенностями использования Terraform](../../helpers/terraform-howto#k8s-terraform-howto) в сервисе Managed Containers.

1. [Установите Terraform и настройте окружение](../../../../../tools-for-using-services/terraform/quick-start), если это еще не сделано.

1. [Установите OpenStack CLI](../../../../../tools-for-using-services/cli/openstack-cli#tools-cli-openstack) и [пройдите авторизацию](../../../../../tools-for-using-services/cli/openstack-cli#tools-cli-openstack), если этого еще не сделано.

1. Создайте конфигурационный файл Terraform.

   <info>

   
   В следующих шагах перечислены только основные параметры ресурсов Terraform, которые нужно указать в этом файле. Полный список параметров приведен в [документации](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs) Terraform-провайдера для [кластера Kubernetes](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_cluster.md).
   

   </info>

## 1. Подготовьте необходимые источники данных {params[number=1.2;position=prefix;anchor=k8s-create-terraform-prepare-data-sources]}

1. Определите, какой тип виртуальной машины будет использоваться для master-узлов кластера:

   1. Выполните команду:

      ```console
      openstack flavor list
      ```

      Будут выведены доступные типы виртуальных машин.

   1. Выберите нужный тип виртуальной машины и запишите ее имя из колонки **Name**.

1. Определите версию Kubernetes, с которой необходимо создать кластер:

   1. Добавьте в конфигурационный файл следующие строки:

      ```hcl
      data "vkcs_kubernetes_clustertemplates" "k8s-template-list" {}

      output "k8s-version-list" {
          value = data.vkcs_kubernetes_clustertemplates.k8s-template-list.cluster_templates.*.version
      }
      ```

   1. Выполните команду:

      ```console
      terraform refresh
      ```

   1. Выполните команду:

      ```hcl
      terraform output k8s-version-list
      ```

      Будет выведен список доступных версий Kubernetes.

   1. Выберите нужную версию Kubernetes и запишите ее номер.

1. Добавьте в конфигурационный файл источники данных:

   1. [Шаблон виртуальной машины](../../../concepts/flavors#k8s-flavors-vm-flavor) для master-узлов. Пример:

      ```hcl
      data "vkcs_compute_flavor" "k8s-master-flavor" {
          name = "STD3-2-4"
      }
      ```

      В качестве имени шаблона укажите имя, полученное ранее.

   1. Шаблон кластера. Пример:

      ```hcl
      data "vkcs_kubernetes_clustertemplate" "k8s-template" {
          version = "<ВЕРСИЯ_KUBERNETES>"
      }
      ```

      В качестве версии укажите номер версии, полученный ранее.

## 2. Опишите конфигурацию кластера {params[number=1.3;position=prefix;anchor=k8s-create-terraform-describe-conf]}

Добавьте в конфигурационный файл ресурс кластера:

```hcl
resource "vkcs_kubernetes_cluster" "k8s-cluster" {
  name                     = "k8s-cluster"
  cluster_type             = "<ТИП_КЛАСТЕРА>"
  cluster_template_id      = data.vkcs_kubernetes_clustertemplate.k8s-template.id
  master_flavor            = data.vkcs_compute_flavor.k8s-master-flavor.id
  master_count             = <КОЛИЧЕСТВО_MASTER_УЗЛОВ>
  labels = {
    cluster_node_volume_type = "<ТИП_ДИСКА>"
  }
  network_id               = "<ИДЕНТИФИКАТОР_СЕТИ>"
  subnet_id                = "<ИДЕНТИФИКАТОР_ПОДСЕТИ>"
  availability_zone        = "<ЗОНА_ДОСТУПНОСТИ>"
  floating_ip_enabled      = true
}
```

Здесь:

- `cluster_type` — тип кластера:

  - `standard` (по умолчанию) — все master-узлы кластера будут располагаться в одной [зоне доступности](../../../../../start/concepts/architecture#architecture-az). Отказоустойчивость обеспечиваетcя на уровне зоны.
  - `regional` — master-узлы кластера будут располагаться в каждой из трех зон доступности, что позволяет сохранить управление даже при отказе одной из зон. Общее количество master-узлов — 3 или более.

- `master_count` — количество master-узлов. Должно быть нечетным числом. Для стандартного кластера количество master-узлов должно быть `1`, `3` или `5`. Для регионального — `3` или `5`. Подробнее в разделе [Архитектура сервиса](../../../concepts/architecture#k8s-architecture).
- `labels.cluster_node_volume_type` — тип диска master-узла для [хранения данных](../../../concepts/storage#k8s-storage-supported-storage-types). Выбранный тип диска влияет на производительность кластера. Доступные значения: `ceph-ssd` (по умолчанию) и `high-iops`.
- `availability_zone` — зона доступности кластера. Используйте параметр, если тип кластера — стандартный. Для региона `Москва` укажите одну из трех зон доступности: `GZ1`, `ME1` или `PA2`.
  
   <info>

   
   Зону доступности `PA2` можно выбрать только для проектов, использующих [SDN Sprut](../../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut).
   

   </info>

- `availability_zones` — зоны доступности кластера. Используйте параметр, если тип кластера — региональный. Для региона `Москва` укажите три зоны доступности: `["GZ1", "ME1", "PA2"]`. Если кластер региональный и параметр `availability_zones` не указан, зоны доступности будут подставлены автоматически.
- `network_id` и `subnet_id` — идентификаторы сети и подсети соответственно. Их можно задать разными способами:

  <tabs>
  <tablist>
  <tab>Задать идентификаторы</tab>
  <tab>Использовать источники данных</tab>
  <tab>Использовать созданные ресурсы</tab>
  </tablist>
  <tabpanel>
  
  

  Если нужные сети и подсети уже существуют и вам известны их идентификаторы, укажите идентификаторы явно.

  Пример:

  ```hcl
  resource "vkcs_kubernetes_cluster" "k8s-cluster" {
    name                = "k8s-cluster"
    ...
    network_id          = "sample-id-4212-a090-9f30519275e5"
    subnet_id           = "sample-id-4bd6-bda4-f66dc7fbaa4f"
    ...
  }
  ```

  
  
  </tabpanel>
  <tabpanel>
  
  

  Если нужные сети и подсети уже существуют, но вам неизвестны их идентификаторы, укажите соответствующие источники данных и получите идентификаторы.

  Пример:

  ```hcl
  ...
  data "vkcs_networking_network" "k8s-network" {
      name = "default"
  }
  data "vkcs_networking_subnet" "k8s-subnet" {
      name = "default_subnet"
      network_id = data.vkcs_networking_network.k8s-network.id
  }
  ...
  resource "vkcs_kubernetes_cluster" "k8s-cluster" {
    name                = "k8s-cluster"
    ...
    network_id          = data.vkcs_networking_network.k8s-network.id
    subnet_id           = data.vkcs_networking_subnet.k8s-subnet.id
    ...
  }
  ```

  
  
  </tabpanel>
  <tabpanel>
  
  

  Если нужные сети и подсети еще не существуют, создайте их и получите идентификаторы:

  ```hcl
  ...
  resource "vkcs_networking_network" "k8s-network" {
  name           = "default"
  admin_state_up = "true"
  }
  resource "vkcs_networking_subnet" "k8s-subnet" {
      name       = "default_subnet"
      network_id = vkcs_networking_network.k8s-network.id
      cidr       = "<Адрес подсети вида 192.168.0.0/24>"
  }
  ...
  resource "vkcs_kubernetes_cluster" "k8s-cluster" {
    name                = "k8s-cluster"
    ...
    network_id          = vkcs_networking_network.k8s-network.id
    subnet_id           = vkcs_networking_subnet.k8s-subnet.id
    ...
  }
  ```

  
  
  </tabpanel>
  </tabs>

    <info>

    
    Чтобы создать кластер без доступа в интернет, укажите сеть с подключенным [Shadow port](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-shadow-port).
    

    </info>

- `floating_ip_enabled` — назначить публичный IP-адрес для API-кластера:

  - `true` — при создании кластера ему будет назначен [Floating IP-адрес](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) для доступа к кластеру из интернета. Для назначения такого IP-адреса необходимо, чтобы подсеть кластера с идентификатором `subnet_id` была [подключена](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-internet-access) к маршрутизатору c доступом к внешней сети.
  - `false` — кластеру не будет назначен Floating IP-адрес.

Чтобы установить аддоны в кластер с помощью Terraform, [получите список доступных аддонов](../../addons/manage-addons#k8s-manage-addons-available) и [установите нужные](../../addons/advanced-installation#k8s-advanced-installation).

## 3. Опишите конфигурацию одной или нескольких групп worker-узлов {params[number=1.4;position=prefix;anchor=k8s-create-terraform-describe-workers]}

<info>


Это необязательный шаг.
С помощью Terraform можно создать кластер только из master-узлов, а группы worker-узлов добавить позднее.

</info>

Эта операция подробно описана в разделе [Управление группой worker-узлов](../../manage-node-group#k8s-manage-node-group).

## 4. Запустите процедуру создания кластера {params[number=1.5;position=prefix;anchor=k8s-create-terraform-apply]}

1. Проверьте конфигурационный файл Terraform на корректность:

   ```console
   terraform validate
   ```

1. Ознакомьтесь с планируемыми изменениями:

   ```console
   terraform plan
   ```

1. Примените планируемые изменения:

   ```console
   terraform apply
   ```

   Начнется создание кластера Kubernetes. Этот процесс может занять длительное время, в зависимости от размера кластера.

## Что дальше? {params[number=1.6;position=prefix;anchor=k8s-create-terraform-what-next]}

- [Настройте окружение](../../../connect#k8s-connect) на хосте, с которого планируется подключаться к кластеру.
- [Познакомьтесь со сценариями использования](../../../how-to-guides#k8s-how-to-guides) кластера.
- [Познакомьтесь с концепциями](../../../concepts#k8s-concepts) сервиса Managed Containers.