# Управление доступом по API {params[number=1;position=prefix;anchor=rest-api-enable]}

Активация доступа по API необходима для работы c VK Cloud при помощи публичного API и дополнительных инструментов, таких как OpenStack CLI, Terraform, kubectl и другие.

## Активация доступа по API {params[number=1.1;position=prefix;anchor=rest-api-enable-activate]}

1. [Создайте](../../../../access/iam/instructions/service-account-manage#service-account-create) сервисную учетную запись, если это еще не сделано.
1. Получите доступ к API, если это еще не сделано:

   1. [Скачайте OpenStack RC-файл](../../../../access/iam/instructions/service-account-manage#service-account-download-rc-file).
   1. [Авторизуйтесь в OpenStack CLI с помощью СУЗ](../../../../access/iam/instructions/service-account-manage#service-account-authorize).

1. Нажмите на имя пользователя в шапке страницы и включите доступ по API одним из способов:

      <tabs>
      <tablist>
      <tab>Настройки проекта</tab>
      <tab>Настройки аккаунта</tab>
      </tablist>
      <tabpanel>
      
      

      1. Из выпадающего списка выберите **Настройки проекта**.
      1. На вкладке **Доступ по API** нажмите **Активировать доступ по API**.

      
      
      </tabpanel>
      <tabpanel>
      
      

      1. Из выпадающего списка выберите **Настройки аккаунта**.
      1. Перейдите в раздел **Безопасность** аккаунта VK Cloud.
      1. В блоке **Дополнительные доступы** включите опцию **Доступ по API**.

      
      
      </tabpanel>
      </tabs>

## Деактивация доступа по API {params[number=1.2;position=prefix;anchor=rest-api-enable-deactivate]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Нажмите на имя пользователя в шапке страницы и выберите **Настройки аккаунта**.
1. В разделе **Безопасность** отключите опцию **Доступ по API**.
