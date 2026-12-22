# Terraform көмегімен кластер құру {params[number=1;position=prefix;anchor=k8s-create-terraform]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Kubernetes кластерін тек Terraform арқылы ғана емес, сонымен қатар [VK Cloud жеке кабинеті](../create-webui#k8s-create-webui) арқылы да құруға болады.

Әртүрлі кластерлерді құруға арналған дайын конфигурациялық файлдар мысалдары Terraform бөлімінде [келтірілген](../../../../../tools-for-using-services/terraform/how-to-guides/k8s/create).

<warn>


Кластерді құру кезінде оған [сервистік жүктемелік балансировщик](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types) құрылады. NGINX Ingress Controller [аддоны](../../../concepts/addons-and-settings/addons#k8s-addons) таңдалған жағдайда оған [стандартты жүктемелік балансировщик](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types) құрылады.

Балансировщиктерді пайдалану [тарифтеленеді](../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

## Кластерді құру алдында {params[number=1.1;position=prefix;anchor=k8s-create-terraform-prepare]}

1. Кластерді құру жоспарланып отырған [аймақ](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) үшін қолжетімді ресурстармен және [квоталармен](../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) танысыңыз. Әртүрлі аймақтар үшін әртүрлі квоталар бапталған болуы мүмкін.

   Қажет болса, квоталарды [ұлғайтыңыз](../../../../../tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota).

1. Managed Containers сервисіндегі [Terraform пайдалану ерекшеліктерімен](../../helpers/terraform-howto#k8s-terraform-howto) танысыңыз.

1. Егер бұл әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../tools-for-using-services/terraform/quick-start).

1. Егер бұл әлі жасалмаса, [OpenStack CLI орнатыңыз](../../../../../tools-for-using-services/cli/openstack-cli#tools-cli-openstack) және [авторизациядан өтіңіз](../../../../../tools-for-using-services/cli/openstack-cli#tools-cli-openstack).

1. Terraform конфигурациялық файлын жасаңыз.

   <info>

   

   Келесі қадамдарда осы файлда көрсету қажет Terraform ресурстарының тек негізгі параметрлері келтірілген. Параметрлердің толық тізімі [құжаттамада](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs) [Kubernetes кластеріне](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_cluster.md) арналған Terraform-провайдер үшін берілген.

   

   </info>

## 1. Қажетті дереккөздерді дайындаңыз {params[number=1.2;position=prefix;anchor=k8s-create-terraform-prepare-data-sources]}

1. Кластердің master-түйіндері үшін виртуалды машинаның қай түрі пайдаланылатынын анықтаңыз:

   1. Келесі пәрменді орындаңыз:

      ```console
      openstack flavor list
      ```

      Қолжетімді виртуалды машина түрлері шығарылады.

   1. Қажетті виртуалды машина түрін таңдап, оның атын **Name** бағанынан жазып алыңыз.

1. Кластер қай Kubernetes нұсқасымен құрылуы керек екенін анықтаңыз:

   1. Конфигурациялық файлға келесі жолдарды қосыңыз:

      ```hcl
      data "vkcs_kubernetes_clustertemplates" "k8s-template-list" {}

      output "k8s-version-list" {
          value = data.vkcs_kubernetes_clustertemplates.k8s-template-list.cluster_templates.*.version
      }
      ```

   1. Келесі пәрменді орындаңыз:

      ```console
      terraform refresh
      ```

   1. Келесі пәрменді орындаңыз:

      ```hcl
      terraform output k8s-version-list
      ```

      Kubernetes-тің қолжетімді нұсқаларының тізімі шығарылады.

   1. Қажетті Kubernetes нұсқасын таңдап, оның нөмірін жазып алыңыз.

1. Конфигурациялық файлға дереккөздерді қосыңыз:

   1. Master-түйіндерге арналған [виртуалды машина шаблоны](../../../concepts/flavors#k8s-flavors-vm-flavor). Мысал:

      ```hcl
      data "vkcs_compute_flavor" "k8s-master-flavor" {
          name = "STD3-2-4"
      }
      ```

      Шаблон атауы ретінде бұрын алынған атты көрсетіңіз.

   1. Кластер шаблоны. Мысал:

      ```hcl
      data "vkcs_kubernetes_clustertemplate" "k8s-template" {
          version = "<ВЕРСИЯ_KUBERNETES>"
      }
      ```

      Нұсқа ретінде бұрын алынған нұсқа нөмірін көрсетіңіз.

## 2. Кластер конфигурациясын сипаттаңыз {params[number=1.3;position=prefix;anchor=k8s-create-terraform-describe-conf]}

Кластер ресурсын конфигурациялық файлға қосыңыз:

```hcl
resource "vkcs_kubernetes_cluster" "k8s-cluster" {
  name                     = "k8s-cluster"
  cluster_type             = "<КЛАСТЕР_ТҮРІ>"
  cluster_template_id      = data.vkcs_kubernetes_clustertemplate.k8s-template.id
  master_flavor            = data.vkcs_compute_flavor.k8s-master-flavor.id
  master_count             = <MASTER_ТОБТАРЫНЫҢ_САНЫ>
  labels = {
    cluster_node_volume_type = "<ДИСК_ТҮРІ>"
  }
  network_id               = "<ЖЕЛІ_ИДЕНТИФИКАТОРЫ>"
  subnet_id                = "<ІШКИ_ЖЕЛІ_ИДЕНТИФИКАТОРЫ>"
  availability_zone        = "<ҚОЛЖЕТІМДІЛІК_ЗОНАСЫ>"
  floating_ip_enabled      = true
}
```

Мұнда:

- `cluster_type` — кластер түрі:

  - `standard` (әдепкі бойынша) — кластердің барлық master-тобтары бір [қолжетімділік зонасында](../../../../../start/concepts/architecture#architecture-az) орналасады. Ақауға төзімділік зона деңгейінде қамтамасыз етіледі.
  - `regional` — кластердің master-тобтары үш қолжетімділік зонасының әрқайсысында орналасады, бұл зоналардың бірі істен шыққанда да басқаруды сақтауға мүмкіндік береді. Master-тобтардың жалпы саны — 3 немесе одан көп.

- `master_count` — master-тобтардың саны. Тақ сан болуы тиіс. Стандартты кластер үшін master-тобтардың саны `1`, `3` немесе `5` болуы керек. Өңірлік кластер үшін — `3` немесе `5`. Толығырақ [Сервистің архитектурасы](../../../concepts/architecture#k8s-architecture) бөлімінде.
- `labels.cluster_node_volume_type` — [деректерді сақтау](../../../concepts/storage#k8s-storage-supported-storage-types) үшін master-тобының дискінің түрі. Таңдалған диск түрі кластердің өнімділігіне әсер етеді. Қолжетімді мәндер: `ceph-ssd` (әдепкі бойынша) және `high-iops`.
- `availability_zone` — кластердің қолжетімділік зонасы. Параметрді кластер түрі стандартты болғанда қолданыңыз. `Мәскеу` өңірі үшін үш қолжетімділік зонасының бірін көрсетіңіз: `GZ1`, `ME1` немесе `PA2`.

   <info>

   
   `PA2` қолжетімділік зонасын [SDN Sprut](../../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) қолданатын жобалар үшін ғана таңдауға болады.
   

   </info>

- `availability_zones` — кластердің қолжетімділік зоналары. Параметрді кластер түрі өңірлік болғанда қолданыңыз. `Мәскеу` өңірі үшін үш қолжетімділік зонасын көрсетіңіз: `["GZ1", "ME1", "PA2"]`. Егер кластер өңірлік болса және `availability_zones` параметрі көрсетілмесе, қолжетімділік зоналары автоматты түрде орнатылады.
- `network_id` және `subnet_id` — сәйкесінше желі мен ішкі желінің идентификаторлары. Оларды әртүрлі тәсілдермен көрсетуге болады:

  <tabs>
  <tablist>
  <tab>Идентификаторларды көрсету</tab>
  <tab>Деректер көздерін қолдану</tab>
  <tab>Жасалған ресурстарды қолдану</tab>
  </tablist>
  <tabpanel>
  
  

  Егер қажетті желілер мен ішкі желілер бұрыннан бар болса және олардың идентификаторларын білсеңіз, идентификаторларды тікелей көрсетіңіз.

  Мысал:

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
  
  

  Егер қажетті желілер мен ішкі желілер бұрыннан бар болса, бірақ олардың идентификаторларын білмесеңіз, сәйкес деректер көздерін көрсетіп, идентификаторларды алыңыз.

  Мысал:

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
  
  

  Егер қажетті желілер мен ішкі желілер әлі жоқ болса, оларды жасап, идентификаторларын алыңыз:

  ```hcl
  ...
  resource "vkcs_networking_network" "k8s-network" {
  name           = "default"
  admin_state_up = "true"
  }
  resource "vkcs_networking_subnet" "k8s-subnet" {
      name       = "default_subnet"
      network_id = vkcs_networking_network.k8s-network.id
      cidr       = "<192.168.0.0/24 түріндегі ішкі желі адресі>"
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

    
    Интернетке шығу мүмкіндігі жоқ кластерді жасау үшін [Shadow port](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-shadow-port) қосылған желіні көрсетіңіз.
    

    </info>

- `floating_ip_enabled` — кластер API-сі үшін публичный IP-адрес тағайындау:

  - `true` — кластер жасалғанда оған интернеттен кластерге қолжетімділік үшін [Floating IP-адрес](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) тағайындалады. Мұндай IP-адресті тағайындау үшін `subnet_id` идентификаторы бар кластердің ішкі желісі сыртқы желіге қолжетімділігі бар маршрутизаторға [қосылған](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-internet-access) болуы қажет.
  - `false` — кластерге Floating IP-адрес тағайындалмайды.

Terraform көмегімен кластерге аддондарды орнату үшін [қолжетімді аддондар тізімін алыңыз](../../addons/manage-addons#k8s-manage-addons-available) және [қажеттілерін орнатыңыз](../../addons/advanced-installation#k8s-advanced-installation).

## 3. Бір немесе бірнеше worker-түйіндер тобының конфигурациясын сипаттаңыз {params[number=1.4;position=prefix;anchor=k8s-create-terraform-describe-workers]}

<info>



Бұл міндетті емес қадам.
Terraform көмегімен тек master-түйіндерден тұратын кластер құрып, worker-түйіндер топтарын кейінірек қосуға болады.

</info>

Бұл операция [Worker-түйіндер тобын басқару](../../manage-node-group#k8s-manage-node-group) бөлімінде егжей-тегжейлі сипатталған.

## 4. Кластерді құру процедурасын іске қосыңыз {params[number=1.5;position=prefix;anchor=k8s-create-terraform-apply]}

1. Terraform конфигурациялық файлының дұрыстығын тексеріңіз:

   ```console
   terraform validate
   ```

1. Жоспарланған өзгерістермен танысыңыз:

   ```console
   terraform plan
   ```

1. Жоспарланған өзгерістерді қолданыңыз:

   ```console
   terraform apply
   ```

   Kubernetes кластерін құру басталады. Бұл процесс кластер өлшеміне байланысты ұзақ уақыт алуы мүмкін.

## Келесі не? {params[number=1.6;position=prefix;anchor=k8s-create-terraform-what-next]}

- Кластерге қосылу жоспарланып отырған хостта [ортаны баптаңыз](../../../connect#k8s-connect).
- Кластерді [пайдалану сценарийлерімен танысыңыз](../../../how-to-guides#k8s-how-to-guides).
- Managed Containers сервисінің [тұжырымдамаларымен танысыңыз](../../../concepts#k8s-concepts).