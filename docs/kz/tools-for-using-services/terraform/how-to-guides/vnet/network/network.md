# Желілерді жасау {params[number=1;position=prefix;anchor=terraform-network]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Мақалада Cloud Network қызметінде Terraform көмегімен бұлтты желілерді жасау мысалдары келтірілген:

- жеке желі;
- интернетке қолжетімділігі бар желі;
- Floating IP-мекенжайына байланған порты бар желі.

Желілерді жасау кезінде мыналар қолданылады:

- Ресурстар (resource):

  - [vkcs_networking_network](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_network.md);
  - [vkcs_networking_subnet](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_subnet.md);
  - [vkcs_networking_router](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_router.md);
  - [vkcs_networking_router_interface](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_router_interface.md);
  - [vkcs_networking_port](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_port.md);
  - [vkcs_networking_floatingip](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_floatingip.md).

- Деректер көздері (data source):

  - [vkcs_networking_network](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_network.md);
  - [vkcs_networking_subnet](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_subnet.md);
  - [vkcs_networking_router](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_router.md);
  - [vkcs_networking_port](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_port.md).

Параметрлердің толық сипаттамасы — [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=terraform-network-prepare]}

1. [Квоталарды](../../../../account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) тексеріңіз. Таңдалған [өңірде](../../../../account/concepts/regions#tools-account-concepts-regions) CDN-ресурсын жасауға жеткілікті ресурс бар екеніне көз жеткізіңіз. Әртүрлі өңірлер үшін әртүрлі квоталар орнатылуы мүмкін.

   Қажет болған жағдайда квоталарды [арттырыңыз](../../../../account/instructions/project-settings/quotas#project-increase-quota).

1. Әлі жасалмаған болса, [Terraform орнатыңыз және провайдерді баптаңыз](../../../quick-start#terraform-quick-start).

## 1. Желі сипаттамасы бар файлды жасаңыз {params[number=1.2;position=prefix;anchor=terraform-network-net-file]}

Terraform конфигурация файлын `network.tf` жасаңыз. Мазмұны қажетті желі түріне байланысты:

<tabs>
<tablist>
<tab>Жеке желі жасау</tab>
<tab>Интернетке қолжетімділігі бар желі жасау</tab>
<tab>Floating IP-мекенжайына байланған порты бар желі жасау</tab>
</tablist>
<tabpanel>



Файлда келесі конфигурациядағы желілік инфрақұрылым сипатталған:

1. `Sprut` SDN-інде `example-tf-net` желісі жасалады.
1. `example-tf-net` желісінде `example-tf-subnet` ішкі желісі жасалады.
1. [Сыртқы желіге](../../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) қосылымы жоқ `Sprut` SDN-інде `example-tf-router` маршрутизаторы жасалады.
1. `example-tf-subnet` ішкі желісі мен `example-tf-router` маршрутизаторы байланыстырылады.


<err>



Ресурстарды бір SDN ішінде орналастырыңыз, әйтпесе олар жасалмайды.

</err>

```hcl

# Create a network
resource "vkcs_networking_network" "example" {
   name       = "example-tf-net"
   sdn        = "sprut"
}
# Create a subnet
resource "vkcs_networking_subnet" "example" {
   name       = "example-tf-subnet"
   network_id = vkcs_networking_network.example.id
   cidr       = "192.168.199.0/24"
}
# Create a router
resource "vkcs_networking_router" "example" {
   name       = "example-tf-router"
   sdn        = "sprut"
}
# Connect the network to the router
resource "vkcs_networking_router_interface" "example" {
   router_id  = vkcs_networking_router.example.id
   subnet_id  = vkcs_networking_subnet.example.id
}

```

</tabpanel>
<tabpanel>



Файлда келесі конфигурациядағы желілік инфрақұрылым сипатталған:

1. `Sprut` SDN-інде `example-tf-net` желісі жасалады.
1. `example-tf-net` желісінде `example-tf-subnet` ішкі желісі жасалады.
1. `Sprut` SDN-індегі [сыртқы желіге](../../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) қосылымы бар `Sprut` SDN-інде `example-tf-router` маршрутизаторы жасалады.
1. `example-tf-subnet` ішкі желісі мен `example-tf-router` маршрутизаторы байланыстырылады.


<err>



Ресурстарды бір SDN ішінде орналастырыңыз, әйтпесе олар жасалмайды.

</err>

```hcl

# Get external network with Internet access
data "vkcs_networking_network" "extnet" {
   sdn        = "sprut"
   external   = true
}
# Create a network
resource "vkcs_networking_network" "example" {
   name       = "example-tf-net"
   sdn        = "sprut"
}
# Create a subnet
resource "vkcs_networking_subnet" "example" {
   name       = "example-tf-subnet"
   network_id = vkcs_networking_network.example.id
   cidr       = "192.168.199.0/24"
}
# Create a router
resource "vkcs_networking_router" "example" {
   name       = "example-tf-router"
   sdn        = "sprut"
   external_network_id = data.vkcs_networking_network.extnet.id
}
# Connect the network to the router
resource "vkcs_networking_router_interface" "example" {
   router_id  = vkcs_networking_router.example.id
   subnet_id  = vkcs_networking_subnet.example.id
}

```

</tabpanel>
<tabpanel>



Файлда келесі конфигурациядағы желілік инфрақұрылым сипатталған:

1. `Sprut` SDN-інде `example-tf-net` желісі жасалады.
1. `example-tf-net` желісінде `example-tf-subnet` ішкі желісі жасалады.
1. `Sprut` SDN-індегі [сыртқы желіге](../../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) қосылымы бар `Sprut` SDN-інде `example-tf-router` маршрутизаторы жасалады.
1. `example-tf-subnet` ішкі желісі мен `example-tf-router` маршрутизаторы байланыстырылады.
1. `192.168.199.23` IP-мекенжайы тағайындалған порт жасалады.
1. Порт Floating IP-мекенжайымен байланыстырылады.


<err>



Ресурстарды бір SDN ішінде орналастырыңыз, әйтпесе олар жасалмайды.

</err>

```hcl

# Get external network with Internet access
data "vkcs_networking_network" "extnet" {
   sdn        = "sprut"
   external   = true
}
# Create a network
resource "vkcs_networking_network" "example" {
   name       = "example-tf-net"
   sdn        = "sprut"
}
# Create a subnet
resource "vkcs_networking_subnet" "example" {
   name       = "example-tf-subnet"
   network_id = vkcs_networking_network.example.id
   cidr       = "192.168.199.0/24"
}
# Create a router
resource "vkcs_networking_router" "example" {
   name       = "example-tf-router"
   sdn        = "sprut"
   external_network_id = data.vkcs_networking_network.extnet.id
}
# Connect the network to the router
resource "vkcs_networking_router_interface" "example" {
   router_id  = vkcs_networking_router.example.id
   subnet_id  = vkcs_networking_subnet.example.id
}
# Create a port
resource "vkcs_networking_port" "example" {
   name = "example_port"
   admin_state_up = "true"
   network_id = vkcs_networking_network.example.id
   fixed_ip {
      subnet_id =  vkcs_networking_subnet.example.id
      ip_address = "192.168.199.23"
      }
}
# Allocate a floating IP with a port
resource "vkcs_networking_floatingip" "associated_fip" {
  pool    = "internet"
  port_id = vkcs_networking_port.example.id
}

```

</tabpanel>
</tabs>

Мұнда:

- `admin_state_up` — ресурсды `true` (қосулы) немесе `false` (өшіккен) статусында жасау.
- `external` — [сыртқы желінің](../../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) белгісі: `true` немесе `false`.
- `external_network_id` — интернетке қолжетімділік үшін сыртқы желінің идентификаторы. Идентификаторды манифестте көрсетуге немесе деректер көзінен алуға болады.

  <details>
  <summary>Мысалдар</summary>


  - `external_network_id = data.vkcs_networking_network.extnet.id`: идентификатор `vkcs_networking_network` деректер көзінен алынады.
  - `external_network_id = "bb76507d-dddd-dddd-dddd-2bca1a4c4cfc"`: VK Cloud жеке кабинетіндегі [желілер тізімінен](../../../../../networks/vnet/instructions/net#vnet-net-view) немесе Openstack CLI арқылы алынған идентификатор көрсетіледі.

  
  </details>

- `fixed_ip` — порт үшін тұрақты IP-мекенжай. Блокта келесі аргументтерді көрсетеңіз:

  - `subnet_id` — порт осы ішкі желідегі IP-мекенжайлардың бірімен байланыстырылады. Тек осы аргумент көрсетілген болса, порт үшін IP-мекенжай ішкі желінің IP-мекенжайлар пулінен автоматты түрде таңдалады.
  - (Қалауыңызша) `ip_address` — порт көрсетілген IP-мекенжаймен байланыстырылады.

- `network_id` — желінің идентификаторы. Мысалдарда ішкі желі жаңа желілде орналастырылған. Ішкі желіні бар желілде де орналастыруға болады, ал идентификаторды манифестте көрсетуғе немесе деректер көзінен алуға болады.

  <details>
  <summary>Мысалдар</summary>


  - `network_id = vkcs_networking_network.example.id`: ішкі желі `vkcs_networking_network` ресурсы жасайтын жаңа желілде орналастырылады.
  - `network_id = data.vkcs_networking_network.example.id`: ішкі желі бар желілде орналастырылады, оның идентификаторы `vkcs_networking_network` деректер көзінен алынады.
  - `network_id = "bb76507d-aaaa-aaaa-aaaa-2bca1a4c4cfc"`: ішкі желі бар желілде орналастырылады. VK Cloud жеке кабинетіндегі [желілер тізімінен](../../../../../networks/vnet/instructions/net#vnet-net-view) немесе Openstack CLI арқылы алынған оның идентификаторы көрсетіледі.

  
  </details>

- `pool` — Floating IP-мекенжайлар пулы: `Sprut` [SDN-і](../../../../../networks/vnet/concepts/sdn#vnet-sdn) үшін `internet`, SDN Neutron үшін `ext-net`.
- `port_id` — Floating IP-мекенжайы байланыстырылатын порттың идентификаторы. Идентификаторды манифестте көрсетуғе, деректер көзінен немесе ресурс жасағаннан кейін алуға болады.

  <details>
  <summary>Мысалдар</summary>


  - `port_id = vkcs_networking_port.example.id`: порттың идентификаторы `vkcs_networking_port` ресурсы жасалғаннан кейін алынады.
  - `port_id = data.vkcs_networking_port.example.id`: порттың идентификаторы `vkcs_networking_port` деректер көзінен алынады.
  - `port_id = "bb76507d-aaaa-aaaa-aaaa-2bca1a4c4cfc"`: VK Cloud жеке кабинетіндегі [желілер тізімінен](../../../../../networks/vnet/instructions/ports#vnet-ports-view) немесе Openstack CLI арқылы алынған идентификатор көрсетілген.

  
  </details>

- `router_id` — ішкі желі байланыстырылатын маршрутизатордың идентификаторы. Мысалда ішкі желі жаңа маршрутизатормен байланыстырылған. Ішкі желіні бар маршрутизатормен де байланыстыруға болады, ал идентификаторды манифестте көрсетуғе немесе деректер көзінен алуға болады.

  <details>
  <summary>Мысалдар</summary>


  - `router_id = vkcs_networking_subnet.example.id`: ішкі желі `vkcs_networking_router` ресурсы жасайтын жаңа маршрутизатормен байланыстырылады.
  - `router_id = data.vkcs_networking_subnet.example.id`: ішкі желі бар маршрутизатормен байланыстырылады, оның идентификаторы `vkcs_networking_router` деректер көзінен алынады.
  - `router_id = "bb76507d-cccc-cccc-cccc-2bca1a4c4cfc"`: ішкі желі бар маршрутизатормен байланыстырылады. VK Cloud жеке кабинетіндегі [маршрутизаторлар тізімінен](../../../../../networks/vnet/instructions/router#vnet-router-view) немесе Openstack CLI арқылы алынған оның идентификаторы көрсетіледі.

  
  </details>

- `sdn` — ресурс (желі, ішкі желі, маршрутизатор және т.б.) жасалатын [SDN](../../../../../networks/vnet/concepts/sdn#vnet-sdn). Қолжетімді мәндер: `neutron`, `sprut`. SDN көрсетілмесе, әдепкі SDN қолданылады. Сіздің жобаңыз үшін қандай SDN қосылғанын [жоба баптауларында](../../../../account/instructions/project-settings/manage#project-sdn-view) білуге болады.
- `subnet_id` — ішкі желінің идентификаторы. Идентификаторды манифестте көрсетуғе, деректер көзінен немесе ресурс жасағаннан кейін алуға болады.

  <details>
  <summary>Мысалдар</summary>


  - `subnet_id = vkcs_networking_subnet.example.id`: ішкі желінің идентификаторы `vkcs_networking_subnet` ресурсы оны жасағаннан кейін алынады.
  - `subnet_id = data.vkcs_networking_subnet.example.id`: ішкі желінің идентификаторы `vkcs_networking_subnet` деректер көзінен алынады.
  - `subnet_id = "bb76507d-bbbb-bbbb-bbbb-2bca1a4c4cfc"`: VK Cloud жеке кабинетіндегі [желілер тізімінен](../../../../../networks/vnet/instructions/net#vnet-net-view) немесе Openstack CLI арқылы алынған ішкі желінің идентификаторы көрсетіледі.

  
  </details>

## 2. Қажетті ресурстарды Terraform көмегімен жасаңыз {params[number=1.3;position=prefix;anchor=terraform-network-create]}

1. Terraform конфигурация файлдарын бір каталогқа орналастырыңыз:

   - `vkcs_provider.tf`;
   - `network.tf`.

1. Осы каталогқа өтіңіз.
1. Конфигурация файлдары дұрыс және қажетті өзгерістерді қамтитынына көз жеткізіңіз:

   ```console
   terraform validate && terraform plan
   ```

1. Өзгерістерді қолданыңыз:

   ```console
   terraform apply
   ```

   Растау сұралғанда `yes` енгізіңіз.

1. Операцияның аяқталуын күтіңіз.

## 3. Конфигурацияның қолданылуын тексеріңіз {params[number=1.4;position=prefix;anchor=terraform-network-check]}

Желі мен инфрақұрылымның сәтті жасалғанына көз жеткізіңіз:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **Виртуалды желілер** → **Желілер** бөліміне өтіңіз. Желі жасалғанын және онда мысалда қосылған барлық ішкі желілер, маршрутизаторлар мен порттар бар екеніне көз жеткізіңіз.

## Қолданылмайтын ресурстарды жойыңыз {params[number=1.5;position=prefix;anchor=terraform-network-delete]}

Terraform көмегімен жасалған ресурстар енді қажет болмаса, оларды жойыңыз:

1. Terraform конфигурация файлдары орналасқан каталогқа өтіңіз.
1. Команданы орындаңыз:

   ```console
   terraform destroy
   ```

   Растау сұралғанда `yes` енгізіңіз.

1. Операцияның аяқталуын күтіңіз.