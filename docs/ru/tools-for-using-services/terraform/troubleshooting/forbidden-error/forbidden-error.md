# Ошибка 403 при создании сервера {params[number=1;position=prefix;anchor=terraform-forbidden-error]}

Ошибка `Working with SDN=NEUTRON is not allowed` при создании сервера через Terraform указывает на то, что ваш проект использует сетевую архитектуру [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut), а конфигурация Terraform пытается обратиться к ресурсам [SDN Neutron](../../../../networks/vnet/concepts/sdn#vnet-sdn-neutron).

### Решение {params[anchor=terraform-forbidden-error-solution]}

1. Убедитесь, что вы используете актуальную версию провайдера VK Cloud. Проверьте версию в файле `vkcs_provider.tf`:

   ```hcl
   terraform {
     required_providers {
       vkcs = {
         source = "vk-cs/vkcs"
         version = ">= 0.18.0"
       }
     }
   }
   ```

   Актуальная версия провайдера приведена в [репозитории провайдера](https://github.com/vk-cs/terraform-provider-vkcs/releases).

1. При необходимости обновите провайдер:

   ```console
   terraform init --upgrade
   ```

1. Проверьте конфигурацию и примените изменения:

   ```console
   terraform validate
   terraform plan
   terraform apply
   ```

Если проблема сохраняется, обратитесь в [техническую поддержку](/ru/contacts) и приложите вывод команды `terraform plan` и версию провайдера.
