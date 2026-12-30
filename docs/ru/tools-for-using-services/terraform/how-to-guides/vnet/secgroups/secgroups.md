# Создание и настройка групп безопасности {params[number=1;position=prefix;anchor=terraform-secgroups]}

В статье приведены примеры создания и настройки групп безопасности в сервисе Cloud Network при помощи Terraform:

- разрешение трафика по определенному протоколу для отдельных портов;
- разрешение трафика по определенному протоколу для всех портов;
- разрешение всего входящего трафика.

При создании и настройке групп безопасности используются:

- Ресурсы (resource):

  - [vkcs_networking_secgroup](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_secgroup.md);
  - [vkcs_networking_secgroup_rule](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_secgroup_rule.md);
  - [vkcs_networking_port](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_port.md);
  - [vkcs_networking_port_secgroup_associate](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_port_secgroup_associate.md).

- Источники данных (data source):

  - [vkcs_networking_secgroup](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_secgroup.md);
  - [vkcs_networking_port](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_port.md).

Полное описание параметров — в [документации провайдера Terraform](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-secgroups-prepare]}

1. Проверьте [квоты](../../../../account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits). Убедитесь, что в выбранном [регионе](../../../../account/concepts/regions#tools-account-concepts-regions) достаточно ресурсов для создания CDN-ресурса. Для разных регионов могут быть настроены разные квоты.

   При необходимости [увеличьте](../../../../account/instructions/project-settings/quotas#project-increase-quota) квоты.

1. [Установите Terraform и настройте провайдер](../../../quick-start#terraform-quick-start), если этого еще не сделано.

## 1. Создайте файл с описанием сети {params[number=1.2;position=prefix;anchor=terraform-secgroups-net-file]}

[Создайте](../network#terraform-network) файл конфигурации Terraform `network.tf` с описанием сетевой инфраструктуры:

- создайте сеть с доступом в интернет, если ограничение нужно настроить для всех портов;
- создайте сеть с доступом в интернет и портом, если нужно настроить ограничение трафика для конкретного порта.

## 2. Создайте файл с описанием групп безопасности {params[number=1.3;position=prefix;anchor=terraform-secgroups-file]}

Создайте файл конфигурации Terraform `secgroup.tf`. Содержание зависит от нужных правил ограничения трафика:

<tabs>
<tablist>
<tab>Для отдельных портов</tab>
<tab>Для всех портов</tab>
<tab>Только входящий трафик</tab>
<tab>Преднастроенные группы</tab>
</tablist>
<tabpanel>



В файле описана следующая конфигурация правил безопасности:

1. Создается группа безопасности `security_group`.
1. В группе создается правило, которое разрешает входящий трафик по протоколу TCP для порта 22.
1. Правило связывается с портом, добавленным в `network.tf`.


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



В файле описана следующая конфигурация правил безопасности:

1. Создается группа безопасности `security_group`.
1. В группе создается правило, которое разрешает входящий трафик по протоколу UDP для всех портов.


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



В файле описана следующая конфигурация правил безопасности:

1. Создается группа безопасности `security_group`.
1. В группе создается правило, которое разрешает весь входящий трафик.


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



В файле описана конфигурация для добавления в проект [преднастроенных групп безопасности](../../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups).

<warn>


Не изменяйте правила и не создавайте преднастроенные группы безопасности через Terraform, если они уже есть в проекте.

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

Здесь:

- `enforce` — признак замены групп безопасности:

  - `true` — группы безопасности, которые уже есть у порта, будут заменены на указанные в манифесте.
  - (по умолчанию) `false` — группы безопасности, которые уже есть у порта, не будут удаляться. Новые группы будут добавлены.

- `direction` — направление траффика: входящий `ingress` или исходящий `egress`.
- `port_id` — идентификатор порта, с которым будет связан Floating IP-адрес. Идентификатор можно указать в манифесте, получить из источника данных или ресурса.

  <details>
  <summary>Примеры</summary>


  - `port_id = vkcs_networking_port.example.id`: идентификатор порта будет получен после создания ресурса `vkcs_networking_port`.
  - `port_id = data.vkcs_networking_port.example.id`: идентификатор порта будет получен из источника данных `vkcs_networking_port`.
  - `port_id = "bb76507d-aaaa-aaaa-aaaa-2bca1a4c4cfc"`: указан идентификатор, полученный из [списка портов](../../../../../networks/vnet/instructions/ports#vnet-ports-view) в личном кабинете VK Cloud или через Openstack CLI.

  
  </details>

- `port_range_max` — верхняя граница разрешенного диапазона портов, целое число от 1 до 65535. Чтобы выбрать все порты, не указывайте аргументы `port_range_min` и `port_range_max`.
- `port_range_min`— нижняя граница разрешенного диапазона портов, целое число от 1 до 65535. Чтобы выбрать все порты, не указывайте аргументы `port_range_min` и `port_range_max`.
- `protocol` — протокол передачи данных. Возможные значения: `tcp`, `udp`, `icmp`, `ah`, `dccp`, `egp`, `esp`, `gre`, `igmp`, `ospf`, `pgm`, `rsvp`, `sctp`, `udplite`, `vrrp`.
- `remote_ip_prefix` — удаленный CIDR, значение должно быть действительным.
- `security_group_id` — идентификатор группы безопасности, для которой создается правило. Идентификатор можно указать в манифесте, получить из источника данных или ресурса.

  <details>
  <summary>Примеры</summary>


  - `port_id = vkcs_networking_port.example.id`: идентификатор группы безопасности будет получен после создания ресурса `vkcs_networking_secgroup`.
  - `port_id = data.vkcs_networking_port.example.id`: идентификатор группы безопасности будет получен из источника данных `vkcs_networking_secgroup`.
  - `port_id = "bb76507d-bbbb-bbbb-bbbb-2bca1a4c4cfc"`: указан идентификатор, полученный из [списка групп безопасности](../../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view) в личном кабинете VK Cloud или через Openstack CLI.

  
  </details>

- `security_group_ids` — массив идентификаторов групп безопасности.

## 3. Создайте необходимые ресурсы с помощью Terraform {params[number=1.4;position=prefix;anchor=terraform-secgroups-create-resource]}

1. Поместите файлы конфигурации Terraform в одну директорию:
  
   - `vkcs_provider.tf`;
   - `network.tf`;
   - `secgroup.tf`.

1. Перейдите в эту директорию.
1. Убедитесь, что конфигурационные файлы корректны и содержат нужные изменения:

   ```console
   terraform validate && terraform plan
   ```

1. Примените изменения:

   ```console
   terraform apply
   ```

   При запросе подтверждения введите `yes`.

1. Дождитесь завершения операции.

## 4. Проверьте применение конфигурации {params[number=1.5;position=prefix;anchor=terraform-secgroups-check]}

Убедитесь, что сеть и инфраструктура были успешно созданы:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Виртуальные сети** → **Настройки firewall**. Убедитесь, что группа безопасности создана и содержит все добавленные в примере правила.

## Удалите неиспользуемые ресурсы {params[number=1.6;position=prefix;anchor=terraform-secgroups-delete]}

Если созданные с помощью Terraform ресурсы больше не нужны, удалите их:

1. Перейдите в директорию с файлами конфигурации Terraform.
1. Выполните команду:

   ```console
   terraform destroy
   ```

   При запросе подтверждения введите `yes`.

1. Дождитесь завершения операции.
