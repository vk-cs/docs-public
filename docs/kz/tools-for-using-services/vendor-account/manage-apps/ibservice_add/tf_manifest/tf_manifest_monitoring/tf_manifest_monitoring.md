# Мониторинг {params[number=1;position=prefix;anchor=tf_manifest_monitoring]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Мониторинг сервис инстансының күйін ВМ-де бақылауға мүмкіндік береді. Агент `health check` көмегімен сервис инстансының қолжетімділігін тексеріп, нәтижесін конфигурацияларды басқару сервисіне жібереді. `health check` алу тайм-ауты әдепкі бойынша 5 мин-қа тең.

<info>



`health check` тайм-аут мәнін Terraform манифестінде баптауға болмайды. Егер сервистің дұрыс жұмыс істеуі үшін бұл мәнді өзгерту қажет болса, [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз.

</info>

Мониторингті скрипттер орындалғаннан кейінгі сервис жұмыс істеуін тексеру ретінде пайдаланыңыз. Егер скрипттерден кейін сервис іске қосылмаса, агент `health check` ала алмайды және сервисді орналастыру қатеден аяқталады.

Мониторингті баптау үшін:

1. Манифестте ВМ-ге агент орнату сипатталғанына көз жеткізіңіз. Егер агент орнатуы сипатталмаса, оны сипаттаңыз (көбірек ақпарат — [ivkcs_user_data ресурсы](/kz/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_user_data/#ivkcs_user_data) бөлімінде).
1. Мониторинг тәсілдерін баптаңыз (`health check` түрлері). `ivkcs_agent_check` ресурсын пайдаланыңыз.

   `health check` түрлері [ivkcs_agent_check ресурсы](/kz/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_agent_check/#ivkcs_agent_check) бөлімінде келтірілген.

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">`health check` баптау мысалы</div>
   <div class="pp-caption-block__content">

   ```hcl
   resource "ivkcs_agent_check" "health" {
     hosts = ["HOST"]
     uuid  = var.instance_uuid
     # Порт арқылы сервис мониторингі
     port_health {
       # IP-мекенжай
       host = "127.0.0.1"
       # Порт
       port    = 9092
       # Мониторинг жиілігі
       period  = "1m"
     }
   }  
   ```
   
   </div>
   </div>

Көрсетілген жиілікпен ВМ-дегі агент конфигурацияларды басқару сервисіне `health check` жібереді.