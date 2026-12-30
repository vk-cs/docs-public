# Создание инстанса MLflow Deploy {params[number=1;position=prefix;anchor=terraform-deploymlflow]}

В статье приведены примеры создания deploy-версии инстанса MLflow при помощи Terraform.

При создании инстанса используются:

- ресурс [vkcs_mlplatform_mlflow_deploy](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/mlplatform_mlflow_deploy.md);
- ресурс [vkcs_mlplatform_mlflow](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/mlplatform_mlflow.md);
- ресурс [vkcs_networking_network](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/networking_network.md);
- источник данных [vkcs_compute_flavor](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/compute_flavor.md);
- источник данных [vkcs_networking_network](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/networking_network.md).

Полное описание параметров — в [документации провайдера Terraform](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Перед созданием инстанса {params[number=1.1;position=prefix;anchor=terraform-deploymlflow-prepare]}

1. Проверьте [квоты](../../../../account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits). Убедитесь, что в выбранном [регионе](../../../../account/concepts/regions#tools-account-concepts-regions) достаточно ресурсов для создания CDN-ресурса. Для разных регионов могут быть настроены разные квоты.

   При необходимости [увеличьте](../../../../account/instructions/project-settings/quotas#project-increase-quota) квоты.

1. [Установите Terraform и настройте провайдер](../../../quick-start#terraform-quick-start), если этого еще не сделано.

1. Убедитесь, что в файле `vkcs_provider.tf` указана версия провайдера 0.6.0 или выше. Если версия провайдера ниже, [обновите провайдер](../../../quick-start#terraform-quick-start-update).

## 1. Создайте файл с описанием инстанса MLflow Deploy {params[number=1.2;position=prefix;anchor=terraform-deploymlflow-instance-file]}

В примере ниже инстанс создается в следующей конфигурации:

- регион по умолчанию, зона доступности `ME1`;
- тип диска `SSD`, размер — 50 ГБ;
- тип диска данных `SSD`, размер — 60 ГБ.
Создайте файл конфигурации Terraform `main.tf` с содержимым:

```hcl
resource "vkcs_mlplatform_mlflow_deploy" "deploy" {
  name               = "tf-example"
  flavor_id          = data.vkcs_compute_flavor.basic.id
  mlflow_instance_id = vkcs_mlplatform_mlflow.mlflow.id
  availability_zone  = "ME1"
  boot_volume = {
    size        = 50
    volume_type = "ceph-ssd"
  }

  data_volumes = [
    {
      size        = 60
      volume_type = "ceph-ssd"
    },
  ]
  networks = [
    {
      network_id = vkcs_networking_network.app.id
    },
  ]
}
```

Здесь:

- `flavor_id` — идентификатор типа ВМ. Идентификатор можно прописать в манифесте или получить из источника данных.

  <details>
  <summary>Примеры</summary>


  - `flavor_id = data.vkcs_compute_flavor.basic.id`: идентификатор берется из источника данных `vkcs_compute_flavor`, который будет сформирован далее.
  - `flavor_id = "aee06bce-xxxx-xxxx-xxxx-ec4210cc6bac"`: указывается идентификатор, полученный через [OpenStack CLI](../../../../cli/openstack-cli#tools-cli-openstack).

  
  </details>

- `mlflow_instance_id` — идентификатор инстанса MLflow для совместной работы. Можно создать новый инстанс или использовать существующий.

  <details>
  <summary>Примеры</summary>


  - `mlflow_instance_id = vkcs_mlplatform_mlflow.mlflow.id`: будет создан новый инстанс MLflow, идентификатор инстанса будет получен после создания ресурса `vkcs_mlplatform_mlflow`. Ресурс будет сформирован далее.
  - `mlflow_instance_id = "a57e9e91-yyyy-yyyy-yyyy-fedc7ac78c33"`: указывается идентификатор существующего инстанса. Идентификатор доступен на странице инстанса MLflow в [личном кабинете](https://cloud.vk.ru/app) VK Cloud.

  
  </details>

- `network_id` — идентификатор сети, в которой будет размещен инстанс. Инстанс может быть размещен в существующей сети или в новой. Идентификатор можно указать в манифесте, получить из источника данных или ресурса.

  <details>
  <summary>Примеры</summary>


  - `network_id = vkcs_networking_network.default.id`: инстанс будет размещен в новой сети, которая будет создана ресурсом `vkcs_networking_network`. Ресурс будет сформирован далее.
  - `network_id = data.vkcs_networking_network.default.id`: инстанс будет размещен в существующей сети, ее идентификатор берется из источника данных `vkcs_networking_network`. Источник будет сформирован далее.
  - `network_id = "bb76507d-yyyy-yyyy-yyyy-2bca1a4c4cfc"`: инстанс будет размещен в существующей сети. Указывается ее идентификатор, полученный из [списка сетей](../../../../../networks/vnet/instructions/net#vnet-net-view) в личном кабинете VK Cloud или через Openstack CLI.

  
  </details>

## 2. (Опционально) Создайте файл с описанием источника данных для типа ВМ {params[number=1.3;position=prefix;anchor=terraform-deploymlflow-vm-file]}

Создайте файл конфигурации Terraform `flavor.tf` c описанием нужного типа ВМ:

```hcl
data "vkcs_compute_flavor" "basic" {
  name = "STD2-4-4"
}
```

Указанный в файле тип ВМ будет использоваться для создания инстанса MLflow Deploy в вашем проекте Terraform.

## 3. (Опционально) Создайте файл с описанием связанного инстанса MLflow {params[number=1.4;position=prefix;anchor=terraform-deploymlflow-mlflow-file]}

Создайте файл конфигурации Terraform `mlflow_instance.tf` c [описанием инстанса MLflow](../mlflow#terraform-mlflow).

## 4. (Опционально) Создайте файл с описанием сетевой инфраструктуры для инстанса {params[number=1.5;position=prefix;anchor=terraform-deploymlflow-net-file]}

Создайте файл конфигурации Terraform `network.tf` с описанием сетевой инфраструктуры для инстанса:

<tabs>
<tablist>
<tab>Описание существующей сети</tab>
<tab>Создание новой сети</tab>
</tablist>
<tabpanel>



Пример описания источника данных для существующей в проекте сети:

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

# Get external network with Inernet access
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

## 5. Создайте необходимые ресурсы с помощью Terraform {params[number=1.6;position=prefix;anchor=terraform-deploymlflow-create]}

1. Поместите файлы конфигурации Terraform в одну директорию:
  
   - `vkcs_provider.tf`;
   - `main.tf`;
   - `flavor.tf` (если создавался);
   - `mlflow_instance.tf`(если создавался);
   - `jh_instance.tf`(если создавался);
   - `network.tf`(если создавался).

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

## 6. Проверьте применение конфигурации {params[number=1.7;position=prefix;anchor=terraform-deploymlflow-check]}

Убедитесь, что инстанс MLflow Deploy был успешно создан:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform** → **Инстансы**. Убедитесь, что инстанс MLflow Deploy создан и активен.

## Удалите неиспользуемые ресурсы {params[number=1.8;position=prefix;anchor=terraform-deploymlflow-delete]}

Если созданные с помощью Terraform ресурсы больше не нужны, удалите их:

1. Перейдите в директорию с файлами конфигурации Terraform.
1. Выполните команду:

   ```console
   terraform destroy
   ```

   При запросе подтверждения введите `yes`.

1. Дождитесь завершения операции.
