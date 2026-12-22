# Файлы конфигурации {params[number=1;position=prefix;anchor=tools-terraform-config]}

При создании ресурсов Terraform работает с файлами конфигурации. Они имеют расширение `.tf`.

Рекомендуется создавать отдельную рабочую директорию для каждого проекта VK Cloud. В рабочей директории размещаются следующие файлы:

- файл конфигурации провайдера (специфичный для проекта);
- файлы конфигурации ресурсов, которые вы планируете создать.


Для корректной работы Terraform требуется дополнительный файл — файл конфигурации зеркала Terraform.

## Файл конфигурации провайдера Terraform {params[number=1.1;position=prefix;anchor=terraform-provider-config]}

Файл содержит информацию о Terraform-провайдерах и данные для аутентификации пользователя в проекте.

Имя файла может быть любым. Рекомендуется использовать имя `provider.tf`, чтобы подчеркнуть, что в файле содержатся основные настройки подключения к VK Cloud.

Файл должен быть размещен во всех рабочих директориях Terraform.

Файл доступен для [скачивания](../../quick-start#terraform-quick-start-prepare) в личном кабинете, на странице [Настройки проекта](https://msk.cloud.vk.ru/app/project/terraform) на вкладке **Terraform**. Скачанный файл имеет имя `vkcs_provider.tf` и содержит данные одного провайдера (`vkcs`). После скачивания отредактируйте файл — укажите в параметре `password` пароль от вашей учетной записи.

Пример содержимого файла:

```console
terraform {
    required_providers {
        vkcs = {
            source = "vk-cs/vkcs"
        }
    }
}

provider "vkcs" {
    # Your user account.
    username = "<user_email>"

    # The password of the account
    password = "<user_password>"

    # The tenant token can be taken from the project Settings tab - > API keys.
    # Project ID will be our token.
    project_id = "<project_ID>"

    # Region name
    region = "<Region>"

    auth_url = "<auth_url>"
}
```

Файл состоит из секций:

- `terraform.required_providers {}` — список используемых провайдеров. Для работы с VK Cloud должен быть указан провайдер `vkcs`, его источник и версии. Если вы собираетесь использовать дополнительные провайдеры, добавьте их в эту секцию.
- `provider "vkcs" {}` — настройки аутентификации в проекте:

  - `password`: укажите пароль от вашей учетной записи;
  - `username`, `project_id`, `region`: значения, указанные в скачанном через личный кабинет файле, валидны для работы с текущим проектом. Эти значения также указаны на странице [Настройки проекта](https://msk.cloud.vk.ru/app/project/terraform) на вкладке **Terraform**.

Значения некоторых параметров зависят от [региона](../../../account/concepts/regions#tools-account-concepts-regions):

- `region`:

  - для региона Москва: `RegionOne`;
  - для региона Казахстан: `kz`;

- `auth_url`:

  - для региона Москва: `https://infra.mail.ru/infra/identity/v3/`;
  - для региона Казахстан: `https://kz.infra.mail.ru/infra/identity/v3/`.

## Файлы конфигурации ресурсов {params[number=1.2;position=prefix;anchor=terraform-resource-config]}

Файлы конфигурации ресурсов описывают ресурсы, которые создаются при помощи Terraform, их настройки и зависимости.

Файлы конфигурации могут иметь любые имена. В примерах в этой документации используются такие принципы именования:

- `variables.tf` — переменные, которые используются в конфигурации. Вынесение часто изменяемых параметров в переменные позволяет легко менять конфигурацию инфраструктуры для нового проекта.
- `main.tf` — содержит конфигурацию основного ресурса, который создается в том или ином [сценарии](../../how-to-guides#terraform-how-to). Например, при [создании виртуальной машины](../../how-to-guides/iaas/create#terraform-iaas-create) в файле `main.tf` рекомендуется размещать конфигурацию виртуальной машины.

Иногда файлы могут именоваться по типам ресурсов, например:

- `network.tf` — описание облачной сети.
- `kubernetes.tf` — описание ресурсов Kubernetes.

Обычно в конфигурации ресурсов используются:

- `resource "resource_type" "resource_name" {}` — создаваемый [ресурс](https://www.terraform.io/language/resources/syntax), например, сеть, подсеть, кластер Kubernetes или кластер базы данных.
- `data "data_type" "data_name" {}` — позволяет использовать [данные](https://www.terraform.io/language/data-sources), указанные вне конфигурации Terraform, которые существуют в облаке или локально. Например, конфигурацию ВМ, шаблон/версию кластера и т.д.
- `variable "parameter" {}` — [входные переменные](https://www.terraform.io/language/values/variables). Используются для объявления переменных, которые применяются в конфигурации (`variables.tf`).
- `output "parameter" {}` — [выходные переменные](https://www.terraform.io/language/values/outputs). Выводят данные в командную строку.

Для определения последовательности создания ресурсов и их зависимостей можно использовать мета-аргумент `depends_on`. Мета-аргумент указывает ресурс, от которого зависит создаваемый ресурс:

```console
depends_on = [
    vkcs_kubernetes_cluster.k8s-cluster,
]
```
Сначала будет создан ресурс, указанный при помощи мета-аргумента, затем — ресурс, для которого указана зависимость.

## Файл конфигурации зеркала Terraform {params[number=1.3;position=prefix;anchor=terraform-mirror-config]}

Этот файл необходим для запуска Terraform, он содержит адрес зеркала Terraform от VK Cloud. Файл должен иметь имя `terraform.rc` для Windows и `.terraformrc` для других ОС. Содержимое файла одинаково для всех проектов и регионов.

Файл доступен для [скачивания](../../quick-start#terraform-quick-start-prepare) на странице [Настройки проекта](https://msk.cloud.vk.ru/app/project/terraform) личного кабинета на вкладке **Terraform**. После скачивания вносить в файл какие-либо изменения не нужно.

Файл должен быть размещен:

- Для Windows — в директории **Application Data** текущего пользователя.
- Для других ОС — в домашней директории пользователя.

Содержимое файла для проектов VK Cloud:

```yaml
provider_installation {
    network_mirror {
        url = "https://terraform-mirror.mcs.mail.ru"
        include = ["registry.terraform.io/*/*"]
    }
    direct {
        exclude = ["registry.terraform.io/*/*"]
    }
}
```