# JupyterHub инстансін жасау {params[number=1;position=prefix;anchor=terraform-jupyterhub]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл мақалада Terraform көмегімен JupyterHub инстансін жасау мысалдары келтірілген.

Инстансті жасау кезінде пайдаланылады:

- [vkcs_mlplatform_jupyterhub](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/mlplatform_jupyterhub.md) ресурсы;
- [vkcs_networking_network](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_network.md) ресурсы;
- [vkcs_compute_flavor](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/compute_flavor.md) деректер көзі;
- [vkcs_networking_network](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_network.md) деректер көзі.

Параметрлердің толық сипаттамасы — [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Инстансті жасамас бұрын {params[number=1.1;position=prefix;anchor=terraform-jupyterhub-prepare]}

1. [Квоталарды](../../../../account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) тексеріңіз. Таңдалған [өңірде](../../../../account/concepts/regions#tools-account-concepts-regions) CDN-ресурсты жасауға жеткілікті ресурс бар екеніне көз жеткізіңіз. Әртүрлі өңірлер үшін әртүрлі квоталар орнатылуы мүмкін.

   Қажет болса, квоталарды [арттырыңыз](../../../../account/instructions/project-settings/quotas#project-increase-quota).

1. Мұны бұрын жасамаған болсаңыз, [Terraform орнатыңіз және провайдерді теңшеріңіз](../../../quick-start#terraform-quick-start).

1. `vkcs_provider.tf` файлында провайдердің 0.6.0 немесе одан жоғары нұсқасы көрсетілгеніне көз жеткізіңіз. Провайдердің нұсқасы төмен болса, оны [жаңартыңыз](../../../quick-start#terraform-quick-start-update).

## 1. JupyterHub инстансінің сипаттамасы бар файлды жасаңыз {params[number=1.2;position=prefix;anchor=terraform-jupyterhub-instance-file]}

Төмендегі мысалда инстанс келесі конфигурацияда жасалады:

- әдепкі өңір, `ME1` қолжетімділік аймағы;
- `SSD` диск түрі;
- пайдаланушы аты — `admin`, құпиясөз — `Password!`;
- деректер дискінің түрі `SSD`, өлшемі — 60 және 70 ГБ.

Terraform конфигурация файлын `main.tf` мына мазмұнмен жасаңыз:

```hcl
resource "vkcs_mlplatform_jupyterhub" "jupyterhub" {
  name              = "tf-example"
  admin_name        = "admin"
  admin_password    = "Password!"
  flavor_id         = data.vkcs_compute_flavor.basic.id
  availability_zone = "ME1"
  boot_volume = {
    volume_type = "ceph-ssd"
  }
  data_volumes = [
    {
      size        = 60
      volume_type = "ceph-ssd"
    },
    {
      size        = 70
      volume_type = "ceph-ssd"
    }
  ]
  networks = [
    {
      network_id = data.vkcs_networking_network.default.id
    },
  ]
}
```

Мұнда:

- `admin_password` — JupyterHub инстансінің әкімшісінің құпиясөзі.

  <details>
  <summary>Құпиясөзге қойылатын талаптар</summary>


  - Құпиясөздің ең аз ұзындығы — 8 таңба.
  - Латын алфавитінің бас және кіші әріптерін қамтуы керек.
  - Кемінде бір цифр және `?`, `!`, `~`, `@`, `#`, `$`, `%`, `^`, `&`, `_`, `-`, `+`, `*`, `=`, `;`, `:`, `,`, `.`, `<`, `>`, `|`, `[`, `]`, `{`, `}`, `(`, `)` арнайы таңбасы болуы керек.

  
  </details>

- `flavor_id` — ВМ түрінің идентификаторы. Идентификаторды манифестке жазуға немесе деректер көзінен алуға болады.

  <details>
  <summary>Мысалдар</summary>


  - `flavor_id = data.vkcs_compute_flavor.basic.id`: идентификатор `vkcs_compute_flavor` деректер көзінен алынады, ол әрі қарай құрылады.
  - `flavor_id = "aee06bce-xxxx-xxxx-xxxx-ec4210cc6bac"`: [OpenStack CLI](../../../../cli/openstack-cli#tools-cli-openstack) арқылы алынған идентификатор көрсетіледі.

  
  </details>

- `network_id` — инстанс орналасатын желінің идентификаторы. Инстанс бар желіде немесе жаңа желіде орналасуы мүмкін. Идентификаторды манифестте көрсетуге, деректер көзінен немесе ресурстан алуға болады.

  <details>
  <summary>Мысалдар</summary>


  - `network_id = vkcs_networking_network.default.id`: инстанс `vkcs_networking_network` ресурсымен жасалатын жаңа желіде орналасады. Ресурс әрі қарай құрылады.
  - `network_id = data.vkcs_networking_network.default.id`: инстанс бар желіде орналасады, оның идентификаторы `vkcs_networking_network` деректер көзінен алынады. Деректер көзі әрі қарай құрылады.
  - `network_id = "bb76507d-yyyy-yyyy-yyyy-2bca1a4c4cfc"`: инстанс бар желіде орналасады. VK Cloud жеке кабинетіндегі [желілер тізімінен](../../../../../networks/vnet/instructions/net#vnet-net-view) немесе Openstack CLI арқылы алынған оның идентификаторы көрсетіледі.

  
  </details>

## 2. (Міндетті емес) ВМ түрі үшін деректер көзінің сипаттамасы бар файлды жасаңыз {params[number=1.3;position=prefix;anchor=terraform-jupyterhub-vm-file]}

Қажетті ВМ түрінің сипаттамасы бар Terraform конфигурация файлын `flavor.tf` жасаңыз:

```hcl
data "vkcs_compute_flavor" "basic" {
  name = "STD2-4-4"
}
```

Файлда көрсетілген ВМ түрі Terraform жобаңызда JupyterHub инстансін жасау үшін пайдаланылады.

## 3. (Міндетті емес) Инстанс үшін желілік инфрақұрылымның сипаттамасы бар файлды жасаңыз {params[number=1.4;position=prefix;anchor=terraform-jupyterhub-net-file]}

Инстанс үшін желілік инфрақұрылымның сипаттамасы бар Terraform конфигурация файлын `network.tf` жасаңыз:

<tabs>
<tablist>
<tab>Бар желінің сипаттамасы</tab>
<tab>Жаңа желі жасау</tab>
</tablist>
<tabpanel>



Жобада бар желі үшін деректер көзінің сипаттамасының мысалы:

```hcl
data "vkcs_networking_network" "default" {
  name = "default"
  sdn = "neutron"
}
```

</tabpanel>
<tabpanel>



```hcl

# Create networks
resource "vkcs_networking_network" "app" {
  name        = "app-tf-example"
  description = "Application network"
  sdn = "neutron"
}

resource "vkcs_networking_subnet" "app" {
  name       = "app-tf-example"
  network_id = vkcs_networking_network.app.id
  cidr       = "192.168.199.0/24"
}

# Get external network with Internet access
data "vkcs_networking_network" "extnet" {
  name = "ext-net"
}

# Create a router to connect netwoks
resource "vkcs_networking_router" "router" {
  name = "router-tf-example"

# Connect router to Internet
  external_network_id = data.vkcs_networking_network.extnet.id
}

# Connect networks to the router
resource "vkcs_networking_router_interface" "app" {
  router_id = vkcs_networking_router.router.id
  subnet_id = vkcs_networking_subnet.app.id
}
```

</tabpanel>
</tabs>

## 4. Қажетті ресурстарды Terraform көмегімен жасаңыз {params[number=1.5;position=prefix;anchor=terraform-jupyterhub-create]}

1. Terraform конфигурация файлдарын бір директорияға орналастырыңыз:

   - `vkcs_provider.tf`;
   - `main.tf`;
   - `flavor.tf` (жасалған болса);
   - `network.tf` (жасалған болса).

1. Осы директорияға өтіңіз.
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

## 5. Конфигурацияның қолданылуын тексеріңіз {params[number=1.6;position=prefix;anchor=terraform-jupyterhub-check]}

JupyterHub инстансі сәтті жасалғанына көз жеткізіңіз:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** → **Инстанстар** бөліміне өтіңіз. JupyterHub инстансі жасалғанына және белсенді екеніне көз жеткізіңіз.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.7;position=prefix;anchor=terraform-jupyterhub-delete]}

Terraform көмегімен жасалған ресурстар енді қажет болмаса, оларды жойыңыз:

1. Terraform конфигурация файлдары орналасқан директорияға өтіңіз.
1. Команданы орындаңыз:

   ```console
   terraform destroy
   ```

   Растау сұралғанда `yes` енгізіңіз.

1. Операцияның аяқталуын күтіңіз.