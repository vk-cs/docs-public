# Қауіпсіздік топтарын жасау және баптау {params[number=1;position=prefix;anchor=terraform-secgroups]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Мақалада Cloud Network қызметінде Terraform көмегімен қауіпсіздік топтарын жасау және баптау мысалдары келтірілген:

- жекелеген порттар үшін белгілі бір протокол бойынша трафикке рұқсат беру;
- барлық порттар үшін белгілі бір протокол бойынша трафикке рұқсат беру;
- барлық кіріс трафиігіне рұқсат беру.

Қауіпсіздік топтарын жасау және баптау кезінде мыналар қолданылады:

- Ресурстар (resource):

  - [vkcs_networking_secgroup](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_secgroup.md);
  - [vkcs_networking_secgroup_rule](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_secgroup_rule.md);
  - [vkcs_networking_port](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_port.md);
  - [vkcs_networking_port_secgroup_associate](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_port_secgroup_associate.md).

- Деректер көздері (data source):

  - [vkcs_networking_secgroup](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_secgroup.md);
  - [vkcs_networking_port](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_port.md).

Параметрлердің толық сипаттамасы — [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=terraform-secgroups-prepare]}

1. [Квоталарды](../../../../account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) тексеріңіз. Таңдалған [өңірде](../../../../account/concepts/regions#tools-account-concepts-regions) CDN-ресурсын жасауға жеткілікті ресурс бар екеніне көз жеткізіңіз. Әртүрлі өңірлер үшін әртүрлі квоталар орнатылуы мүмкін.

   Қажет болған жағдайда квоталарды [арттырыңыз](../../../../account/instructions/project-settings/quotas#project-increase-quota).

1. Егер бұрын жасалмаса, [Terraform орнатыңыз және провайдерді баптаңыз](../../../quick-start#terraform-quick-start).

## 1. Желі сипаттамасы бар файлды жасаңыз {params[number=1.2;position=prefix;anchor=terraform-secgroups-net-file]}

Желілік инфрақұрылымның сипаттамасы бар Terraform конфигурация файлын `network.tf` [жасаңыз](../network#terraform-network):

- егер шектеу барлық порттар үшін орнатылуы керек болса, интернетке қол жетімділігі бар желіні жасаңыз;
- егер трафик шектеуін нақты бір порт үшін баптау қажет болса, интернетке қол жетімділігі бар желі мен портты жасаңыз.

## 2. Қауіпсіздік топтарының сипаттамасы бар файлды жасаңыз {params[number=1.3;position=prefix;anchor=terraform-secgroups-file]}

Terraform конфигурация файлын `secgroup.tf` жасаңыз. Мазмұны қажет трафик шектеу ережелеріне байланысты:

<tabs>
<tablist>
<tab>Жекелеген порттар үшін</tab>
<tab>Барлық порттар үшін</tab>
<tab>Тек кіріс трафиігі</tab>
<tab>Алдын ала бапталған топтар</tab>
</tablist>
<tabpanel>



Файлда мынадақ қауіпсіздік ережелерінің конфигурациясы сипатталған:

1. `security_group` қауіпсіздік тобы жасалады.
1. Топта 22 порты үшін TCP протоколы бойынша кіріс трафиігіне рұқсат беретін ереже жасалады.
1. Ереже `network.tf` файлына қосылған портпен байланыстырылады.


```hcl

# Create a security group
resource "vkcs_networking_secgroup" "example" {
   name = "security_group"
   description = "terraform security group"
}
# Create a security rule
resource "vkcs_networking_secgroup_rule" "example" {
   direction = "ingress"
   port_range_max = 22
   port_range_min = 22
   protocol = "tcp"
   remote_ip_prefix = "0.0.0.0/0"
   security_group_id = vkcs_networking_secgroup.example.id
   description = "secgroup_rule_22_tcp"
}
# Associate the port with the security group
resource "vkcs_networking_port_secgroup_associate" "example" {
   port_id = vkcs_networking_port.example.id
   enforce = true
   security_group_ids = [
   vkcs_networking_secgroup.example.id,
   ]
}
        




```

</tabpanel>
<tabpanel>



Файлда мынадақ қауіпсіздік ережелерінің конфигурациясы сипатталған:

1. `security_group` қауіпсіздік тобы жасалады.
1. Топта барлық порттар үшін UDP протоколы бойынша кіріс трафиігіне рұқсат беретін ереже жасалады.


```hcl

# Create a security group
resource "vkcs_networking_secgroup" "example" {
   name = "security_group"
   description = "terraform security group"
}
# Create a security rule
resource "vkcs_networking_secgroup_rule" "example" {
  description       = "All inbound UDP traffic"
  security_group_id = vkcs_networking_secgroup.example.id
  direction         = "ingress"
  protocol          = "udp"
  remote_ip_prefix  = "0.0.0.0/0"
}
        




```

</tabpanel>
<tabpanel>



Файлда мынадақ қауіпсіздік ережелерінің конфигурациясы сипатталған:

1. `security_group` қауіпсіздік тобы жасалады.
1. Топта барлық кіріс трафиігіне рұқсат беретін ереже жасалады.


```hcl

# Create a security group
resource "vkcs_networking_secgroup" "example" {
   name = "security_group"
   description = "terraform security group"
}
# Create a security rule
resource "vkcs_networking_secgroup_rule" "example" {
  description       = "All inbound UDP traffic"
  security_group_id = vkcs_networking_secgroup.example.id
  direction         = "ingress"
  remote_ip_prefix  = "0.0.0.0/0"
}
        




```

</tabpanel>
<tabpanel>



Файлда жобаға [алдын ала бапталған қауіпсіздік топтарын](../../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) қосу конфигурациясы сипатталған.

<warn>


Егер олар жобада бұрыннан бар болса, ережелерді өзгертпеңіз және алдын ала бапталған қауіпсіздік топтарын Terraform арқылы жасамаңыз.

</warn>


```hcl

        
# SSH
# Create a security group
resource "vkcs_networking_secgroup" "ssh" {
   name = "ssh"
   description = "Security group for SSH"
}

# Create a security rule
resource "vkcs_networking_secgroup_rule" "22-rule" {
  description       = "Ingress traffic 22 port"
  security_group_id = vkcs_networking_secgroup.ssh.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 22
  port_range_min    = 22        
  remote_ip_prefix  = "0.0.0.0/0"

# SSH+WWW
# Create a security group
resource "vkcs_networking_secgroup" "sshwww" {
   name = "ssh+www"
   description = "Security group for SSH and WWW"
}

# Create security rules
resource "vkcs_networking_secgroup_rule" "22-rule" {
  description       = "Ingress traffic 22 port"
  security_group_id = vkcs_networking_secgroup.sshwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 22
  port_range_min    = 22        
  remote_ip_prefix  = "0.0.0.0/0"

resource "vkcs_networking_secgroup_rule" "80-rule" {
  description       = "Ingress traffic 80 port"
  security_group_id = vkcs_networking_secgroup.sshwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 80
  port_range_min    = 80        
  remote_ip_prefix  = "0.0.0.0/0"

resource "vkcs_networking_secgroup_rule" "443-rule" {
  description       = "Ingress traffic 443 port"
  security_group_id = vkcs_networking_secgroup.sshwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 443
  port_range_min    = 443        
  remote_ip_prefix  = "0.0.0.0/0"

# RDP
# Create a security group
resource "vkcs_networking_secgroup" "rdp" {
   name = "rdp"
   description = "Security group for RDP"
}

# Create a security rule
resource "vkcs_networking_secgroup_rule" "3389-rule" {
  description       = "Ingress traffic 22 port"
  security_group_id = vkcs_networking_secgroup.rdp.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 3389
  port_range_min    = 3389        
  remote_ip_prefix  = "0.0.0.0/0"

# RDP+WWW
# Create a security group
resource "vkcs_networking_secgroup" "rdpwww" {
   name = "rdp+www"
   description = "Security group for RDP and WWW"
}

# Create security rules
resource "vkcs_networking_secgroup_rule" "3389-rule" {
  description       = "Ingress traffic 3389 port"
  security_group_id = vkcs_networking_secgroup.rdpwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 3389
  port_range_min    = 3389        
  remote_ip_prefix  = "0.0.0.0/0"

resource "vkcs_networking_secgroup_rule" "80-rule" {
  description       = "Ingress traffic 80 port"
  security_group_id = vkcs_networking_secgroup.rdpwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 80
  port_range_min    = 80        
  remote_ip_prefix  = "0.0.0.0/0"

resource "vkcs_networking_secgroup_rule" "443-rule" {
  description       = "Ingress traffic 443 port"
  security_group_id = vkcs_networking_secgroup.rdpwww.id
  direction         = "ingress"
  protocol          = "tcp"
  port_range_max    = 443
  port_range_min    = 443        
  remote_ip_prefix  = "0.0.0.0/0"

# ALL
# Create a security group
resource "vkcs_networking_secgroup" "all" {
   name = "all"
   description = "Security group to allow all the ingress traffic"
}

# Create a security rule
resource "vkcs_networking_secgroup_rule" "all-rule" {
  description       = "Ingress traffic all ports"
  security_group_id = vkcs_networking_secgroup.all.id
  direction         = "ingress"
  protocol          = "tcp"
  remote_ip_prefix  = "0.0.0.0/0"
```

</tabpanel>
</tabs>

Мұнда:

- `enforce` — қауіпсіздік топтарын ауыстыру белгісі:

  - `true` — портта бұрыннан бар қауіпсіздік топтары манифестте көрсетілген топтармен ауыстырылады.
  - (әдепкі бойынша) `false` — портта бұрыннан бар қауіпсіздік топтары жойылмайды. Жаңа топтар қосылады.

- `direction` — трафик бағыты: кіріс `ingress` немесе шығыс `egress`.
- `port_id` — Floating IP-адрес байланыстырылатын порттың идентификаторы. Идентификаторды манифестте көрсетуге, деректер көзінен немесе ресурстан алуға болады.

  <details>
  <summary>Мысалдар</summary>


  - `port_id = vkcs_networking_port.example.id`: порттың идентификаторы `vkcs_networking_port` ресурсы жасалғаннан кейін алынады.
  - `port_id = data.vkcs_networking_port.example.id`: порттың идентификаторы `vkcs_networking_port` деректер көзінен алынады.
  - `port_id = "bb76507d-aaaa-aaaa-aaaa-2bca1a4c4cfc"`: VK Cloud жеке кабинетіндегі [порттар тізімінен](../../../../../networks/vnet/instructions/ports#vnet-ports-view) немесе Openstack CLI арқылы алынған идентификатор көрсетілген.

  
  </details>

- `port_range_max` — рұқсат етілген порттар диапазонының жоғарғы шегі, 1-ден 65535-ке дейінгі бүтін сан. Барлық порттарды таңдау үшін `port_range_min` және `port_range_max` аргументтерін көрсетпеңіз.
- `port_range_min` — рұқсат етілген порттар диапазонының төменгі шегі, 1-ден 65535-ке дейінгі бүтін сан. Барлық порттарды таңдау үшін `port_range_min` және `port_range_max` аргументтерін көрсетпеңіз.
- `protocol` — деректерді беру протоколы. Мүмкін мәндер: `tcp`, `udp`, `icmp`, `ah`, `dccp`, `egp`, `esp`, `gre`, `igmp`, `ospf`, `pgm`, `rsvp`, `sctp`, `udplite`, `vrrp`.
- `remote_ip_prefix` — қашықтағы CIDR, мәні жарамды болуы керек.
- `security_group_id` — ереже жасалатын қауіпсіздік тобының идентификаторы. Идентификаторды манифестте көрсетуге, деректер көзінен немесе ресурстан алуға болады.

  <details>
  <summary>Мысалдар</summary>


  - `port_id = vkcs_networking_port.example.id`: қауіпсіздік тобының идентификаторы `vkcs_networking_secgroup` ресурсы жасалғаннан кейін алынады.
  - `port_id = data.vkcs_networking_port.example.id`: қауіпсіздік тобының идентификаторы `vkcs_networking_secgroup` деректер көзінен алынады.
  - `port_id = "bb76507d-bbbb-bbbb-bbbb-2bca1a4c4cfc"`: VK Cloud жеке кабинетіндегі [қауіпсіздік топтарының тізімінен](../../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view) немесе Openstack CLI арқылы алынған идентификатор көрсетілген.

  
  </details>

- `security_group_ids` — қауіпсіздік топтарының идентификаторлары массиві.

## 3. Қажетті ресурстарды Terraform көмегімен жасаңыз {params[number=1.4;position=prefix;anchor=terraform-secgroups-create-resource]}

1. Terraform конфигурация файлдарын бір директорияға орналастырыңыз:

   - `vkcs_provider.tf`;
   - `network.tf`;
   - `secgroup.tf`.

1. Осы директорияға өтіңіз.
1. Конфигурация файлдары дұрыс және қажетті өзгерістермен толтырылғанына көз жеткізіңіз:

   ```console
   terraform validate && terraform plan
   ```

1. Өзгерістерді қолданыңыз:

   ```console
   terraform apply
   ```

   Растау сұралғанда `yes` енгізіңіз.

1. Операцияның аяқталуын күтіңіз.

## 4. Конфигурацияның қолданылуын тексеріңіз {params[number=1.5;position=prefix;anchor=terraform-secgroups-check]}

Желі мен инфрақұрылым сәтті жасалғанына көз жеткізіңіз:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **Виртуалды желілер** → **Firewall баптаулары** бөліміне өтіңіз. Қауіпсіздік тобы жасалғанын және мысалда қосылған барлық ережелерді қамтитынын тексеріңіз.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.6;position=prefix;anchor=terraform-secgroups-delete]}

Егер Terraform көмегімен жасалған ресурстар енді қажет болмаса, оларды жойыңыз:

1. Terraform конфигурация файлдары орналасқан директорияға өтіңіз.
1. Команданы орындаңыз:

   ```console
   terraform destroy
   ```

   Растау сұралғанда `yes` енгізіңіз.

1. Операцияның аяқталуын күтіңіз.