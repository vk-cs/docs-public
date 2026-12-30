Выходные параметры - это данные, которые генерируются в процессе выполнения манифеста Terraform и развертывания сервиса и которые необходимы пользователю для работы с вашим приложением. Выходные параметры можно передать пользователю по электронной почте.

<warn>


Если выходной параметр содержит чувствительные данные, его описание должно содержать атрибут `sensitive`. В этом случае данные выходного параметра будут переданы пользователю, но не будут сохранены в логах Terraform.

</warn>

С помощью выходных параметров пользователю можно передать:

* IP-адрес созданной ВМ инстанса сервиса.

   <details>
   <summary>Пример выходного параметра</summary>

   ```hcl
   # Вывод IP-адреса ВМ
   output "address" {
     description = "The host IP-address"
     value = vkcs_compute_instance.compute.access_ip_v4
   }
   ```
   
   </details>

* Пароли для первичной настройки инстанса сервиса, сгенерированные скриптом.

   <details>
   <summary>Пример выходного параметра</summary>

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
   
   </details>

* Пароли для первичной настройки инстанса сервиса, сгенерированные с помощью ресурса `random_password`.

   <details>
   <summary>Пример выходного параметра</summary>

   ```hcl
   output "default_password" {
     value     = random_password.user.result
     sensitive = true
   }
   ```
   
   </details>

* Закрытый SSH-ключ для доступа к ВМ инстанса сервиса.

   <details>
   <summary>Пример выходного параметра</summary>

   ```hcl
   output "private_key" {
     value     = ivkcs_ssh_keypair.key.private_key
     sensitive = true
   }
   ```
   
   </details>

   <err>

   

   Выводить закрытый SSH-ключ в `output` без атрибута `sensitive` запрещено.

   

   </err>
