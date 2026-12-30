# Серверді жасау кезіндегі 403 қатесі {params[number=1;position=prefix;anchor=terraform-forbidden-error]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Terraform арқылы серверді жасау кезіндегі `Working with SDN=NEUTRON is not allowed` қатесі сіздің жобаңыз [SDN Sprut](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) желілік архитектурасын пайдаланатынын, ал Terraform конфигурациясы [SDN Neutron](../../../../networks/vnet/concepts/sdn#vnet-sdn-neutron) ресурстарына жүгінуге тырысатынын көрсетеді.

### Шешім {params[anchor=terraform-forbidden-error-solution]}

1. VK Cloud провайдерінің өзекті нұсқасын пайдаланып жүргеніңізге көз жеткізіңіз. Нұсқаны `vkcs_provider.tf` файлынан тексеріңіз:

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

   Провайдердің өзекті нұсқасы [провайдер репозиторийінде](https://github.com/vk-cs/terraform-provider-vkcs/releases) келтірілген.

1. Қажет болса, провайдерді жаңартыңыз:

   ```console
   terraform init --upgrade
   ```

1. Конфигурацияны тексеріп, өзгерістерді қолданыңыз:

   ```console
   terraform validate
   terraform plan
   terraform apply
   ```

Егер мәселе сақталса, [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініп, `terraform plan` командасының нәтижесін және провайдердің нұсқасын тіркеп жіберіңіз.