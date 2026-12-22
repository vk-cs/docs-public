# Быстрый старт {params[number=1;position=prefix;anchor=terraform-quick-start]}

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=terraform-quick-start-prepare]}


1. Установите Terraform c официального [зеркала](https://hashicorp-releases.mcs.mail.ru/terraform) от VK Cloud.
   
1. [Активируйте доступ по API](/ru/tools-for-using-services/api/rest-api/enable-api), если это еще не сделано.
   
1. Нажмите на имя пользователя в шапке страницы, из выпадающего списка выберите **Настройки проекта**.
   
   Будут скачаны файлы с именами  `vkcs_provider.tf` и  `terraform.rc`.

1. Выполните с файлами следующие действия:

   <tabs>
   <tablist>
   <tab>Windows</tab>
   <tab>Другие ОС</tab>
   </tablist>
   <tabpanel>
   
   

   1. Вставьте `%APPDATA%` в адресную строку проводника Windows и скопируйте в открывшуюся директорию `terraform.rc`.
   1. Скопируйте файл `vkcs_provider.tf` в рабочую директорию, из которой вы планируете работать с VK Cloud.

      Под каждый проект VK Cloud рекомендуется создавать отдельную рабочую директорию.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Переименуйте файл конфигурации зеркала Terraform из `terraform.rc` в `.terraformrc`.
   1. Скопируйте файл `.terraformrc` в корень домашней директории пользователя.
   1. Скопируйте файл `vkcs_provider.tf` в рабочую директорию, из которой вы планируете работать с VK Cloud.

      Под каждый проект VK Cloud рекомендуется создавать отдельную рабочую директорию.

   
   
   </tabpanel>
   </tabs>
   




## Инициализация Terraform {params[number=1.2;position=prefix;anchor=terraform-quick-start-init]}



В директории, из которой вы планируете работать с проектом, выполните команду:

```console
terraform init
```

Будут созданы дополнительные файлы, необходимые для работы Terraform.



## Создание ресурсов с помощью Terraform {params[number=1.3;position=prefix;anchor=terraform-quick-start-create]}




1. Создайте конфигурацию ресурсов в рабочей директории — например, конфигурацию для [создания виртуальной машины](../how-to-guides/iaas/create#terraform-iaas-create).


1. Выполните команду:

   ```console
   terraform apply
   ```

   При запросе подтверждения введите `yes`.

1. Дождитесь завершения операции.

Созданные ресурсы появятся в вашем личном кабинете.


## Обновление Terraform {params[number=1.4;position=prefix;anchor=terraform-quick-start-update]}





Если версия провайдера в файле `vkcs_provider.tf` ниже той, которая нужна для создания ресурса, при валидации конфигурации возникнет ошибка. Чтобы ее избежать, обновите провайдер до [последней версии](https://github.com/vk-cs/terraform-provider-vkcs) или версии, указанной в описании ресурса:

1. Откройте файл `vkcs_provider.tf` и измените версию на нужную, например: `version = "~> 0.8.0"`.
1. В терминале выполните команду:

   ```console
   terraform init --upgrade
   ```
