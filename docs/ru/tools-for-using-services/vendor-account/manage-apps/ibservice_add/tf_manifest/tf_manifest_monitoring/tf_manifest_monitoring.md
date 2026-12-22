# Мониторинг {params[number=1;position=prefix;anchor=tf_manifest_monitoring]}

Мониторинг позволяет отслеживать состояние инстанса сервиса на ВМ. Агент проверяет доступность инстанса сервиса с помощью `health check` и передает результат в сервис управления конфигурациями. Тайм-аут получения `health check` по умолчанию равен 5 мин.

<info>



Значение тайм-аута `health check` не настраивается в манифесте Terraform. Если для корректной работы сервиса требуется изменить это значение, отправьте письмо на [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com).

</info>

Используйте мониторинг как проверку работоспособности сервиса после выполнения скриптов. Если сервис не запустился после скриптов, агент не получит `health check` и развертывание сервиса завершится с ошибкой.

Чтобы настроить мониторинг:

1. Убедитесь, что в манифесте описана установка агента на ВМ. Если установка агента не описана, опишите ее (подробнее — в разделе [Ресурс ivkcs_user_data](/ru/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_user_data/#ivkcs_user_data)).
1. Настройте способы мониторинга (типы `health check`). Используйте ресурс `ivkcs_agent_check`.

   Типы `health check` приведены в разделе [Ресурс ivkcs_agent_check](/ru/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_agent_check/#ivkcs_agent_check).

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример настройки `health check`</div>
   <div class="pp-caption-block__content">

   ```hcl
   resource "ivkcs_agent_check" "health" {
     hosts = ["HOST"]
     uuid  = var.instance_uuid

     # Мониторинг сервиса по порту
     port_health {
       # IP-адрес
       host = "127.0.0.1"
       # Порт
       port    = 9092
       # Периодичность мониторинга
       period  = "1m"
     }
   }  
   ```
   
   </div>
   </div>

   С указанной периодичностью агент на ВМ будет передавать `health check` в сервис управления конфигурациями.
