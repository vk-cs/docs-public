# Жылдам бастау {params[number=1;position=prefix;anchor=terraform-quick-start]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=terraform-quick-start-prepare]}


1. Terraform-ды VK Cloud ресми [айнасынан](https://hashicorp-releases.mcs.mail.ru/terraform) орнатыңыз.
   
1. Егер бұл әлі жасалмаса, [API арқылы қолжетімділікті белсендіріңіз](/kz/tools-for-using-services/api/rest-api/enable-api).
   
1. Бет тақырыбындағы пайдаланушы атын басып, ашылмалы тізімнен **Жоба баптаулары** тармағын таңдаңыз.
   
   `vkcs_provider.tf` және `terraform.rc` атауларымен файлдар жүктеледі.

1. Файлдармен келесі әрекеттерді орындаңыз:

   <tabs>
   <tablist>
   <tab>Windows</tab>
   <tab>Басқа ОЖ</tab>
   </tablist>
   <tabpanel>
   
   

   1. Windows шолғышының мекенжай жолағына `%APPDATA%` енгізіп, ашылған директорияға `terraform.rc` файлын көшіріңіз.
   1. `vkcs_provider.tf` файлын VK Cloud платформасымен жұмыс істеуді жоспарлап отырған жұмыс директориясына көшіріңіз.

      Әрбір VK Cloud жобасы үшін бөлек жұмыс директориясын жасау ұсынылады.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Terraform айнасының конфигурация файлын `terraform.rc` атауынан `.terraformrc` атауына қайта атаңыз.
   1. `.terraformrc` файлын пайдаланушының үй директориясының түбіріне көшіріңіз.
   1. `vkcs_provider.tf` файлын VK Cloud платформасымен жұмыс істеуді жоспарлап отырған жұмыс директориясына көшіріңіз.

      Әрбір VK Cloud жобасы үшін бөлек жұмыс директориясын жасау ұсынылады.

   
   
   </tabpanel>
   </tabs>
   





## Terraform-ды инициализациялау {params[number=1.2;position=prefix;anchor=terraform-quick-start-init]}



Жобамен жұмыс істеуді жоспарлап отырған директорияда келесі команданы орындаңыз:

```console
terraform init
```

Terraform жұмысына қажет қосымша файлдар жасалады.




## Terraform көмегімен ресурстарды жасау {params[number=1.3;position=prefix;anchor=terraform-quick-start-create]}




1. Жұмыс директориясында ресурстар конфигурациясын жасаңыз — мысалы, [виртуалды машина жасау](../how-to-guides/iaas/create#terraform-iaas-create) үшін конфигурацияны.


1. Команданы орындаңыз:

   ```console
   terraform apply
   ```

   Растауды сұрағанда, `yes` енгізіңіз.

1. Операцияның аяқталуын күтіңіз.

Жасалған ресурстар жеке кабинетіңізде пайда болады.



## Terraform-ды жаңарту {params[number=1.4;position=prefix;anchor=terraform-quick-start-update]}





Егер `vkcs_provider.tf` файлындағы провайдер нұсқасы ресурс жасауға қажет нұсқадан төмен болса, конфигурацияны валидациялау кезінде қате туындайды. Оны болдырмау үшін провайдерді [соңғы нұсқаға](https://github.com/vk-cs/terraform-provider-vkcs) немесе ресурс сипаттамасында көрсетілген нұсқаға дейін жаңартыңыз:

1. `vkcs_provider.tf` файлын ашып, нұсқаны қажетті мәнге өзгертіңіз, мысалы: `version = "~> 0.8.0"`.
1. Терминалда келесі команданы орындаңыз:

   ```console
   terraform init --upgrade
   ```
