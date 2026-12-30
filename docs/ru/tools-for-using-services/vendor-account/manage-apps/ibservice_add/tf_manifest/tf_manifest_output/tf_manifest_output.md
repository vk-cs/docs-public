# Описание выходных параметров {params[number=1;position=prefix;anchor=tf_manifest_output]}

Опишите выходные параметры, чтобы передать их пользователю по email после выполнения манифеста и развертывания сервиса.

Если выходной параметр содержит чувствительные данные, задайте атрибут `sensitive`. В этом случае данные выходного параметра будут переданы пользователю, но не будут сохранены в логи Terraform.

В выходных параметрах пользователю можно передать:

* IP-адрес созданной ВМ инстанса сервиса.

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример выходного параметра для IP-адреса ВМ</div>
   <div class="pp-caption-block__content">

   ```hcl
   # Вывод IP-адреса ВМ
   output "address" {
     description = "The host IP-address"
     value = vkcs_compute_instance.compute.access_ip_v4
   }
   ```
   
   </div>
   </div>
* Пароли для первичной настройки инстанса сервиса, сгенерированные скриптом.

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример выходного параметра для результатов скрипта</div>
   <div class="pp-caption-block__content">

   ```hcl
   # Выполнение скрипта
   resource "ivkcs_agent_exec" "start" {
     hosts = [local.hosts_name]
     name  = "start"
     uuid  = var.instance_uuid
     step {
       index   = 1
       type    = "bash"
       content = pwgen 25 1
       options {
         timeout                = "10m"
         attempts               = 1
       }
     }

     depends_on = [
       vkcs_compute_instance.compute,
       vkcs_compute_volume_attach.attached,
     ]
   }

   # Запрос результатов скрипта
   data "ivkcs_agent_script_result" "password" {
     uuid  = var.instance_uuid
     host  = local.hosts_names[0]
     group = ivkcs_agent_exec.start.name
     index = 1

     depends_on = [
       ivkcs_agent_exec.start
     ]
   }

   # Вывод результатов скрипта
   output "password" {
     description = "password"
     value = data.ivkcs_agent_script_result.password.result
     sensitive = true
   }
   ```
   
   </div>
   </div>
* Пароли для первичной настройки инстанса сервиса, сгенерированные с помощью ресурса `random_password`.

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример выходного параметра для пароля, сгенерированного с помощью ресурса `random_password`</div>
   <div class="pp-caption-block__content">

   ```hcl
   output "default_password" {
     value     = random_password.user.result
     sensitive = true
   }
   ```
   
   </div>
   </div>
* Закрытый SSH-ключ для доступа к ВМ инстанса сервиса.

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример выходного параметра для закрытого SSH-ключа</div>
   <div class="pp-caption-block__content">

   ```hcl
   output "private_key" {
     value     = ivkcs_ssh_keypair.key.private_key
     sensitive = true
   }
   ```
   
   </div>
   </div>

   <err>

   

   Выводить закрытый SSH-ключ в `output` без атрибута `sensitive` запрещено.

   

   </err>
