# Packer көмегімен бейне жасау {params[number=1;position=prefix;anchor=iaas-packer]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Packer қалаған госттік ОС бар базалық бейнеге және VK Cloud алдын ала орнатылған [конфигурация шаблондарының](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor) кез келгеніне негізделген жаңа ВМ бейнесін жасауға мүмкіндік береді. Жаңа бейненің параметрлері Packer конфигурациялық файлы арқылы орнатылады.

Мысал ретінде QCOW2 форматындағы Альт Сервер 10 ОС бейнесі қолданылады.

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=iaas-packer-preparatory-steps]}

1. Packerдің соңғы нұсқасын [орнатыңыз](https://developer.hashicorp.com/packer/tutorials/docker-get-started/get-started-install-cli).

   <info>

   
   Packerді VK Cloud [айнасынан](https://hashicorp-releases.mcs.mail.ru/packer/) жүктеп алуға болады.
   

   </info>

1. OpenStack клиенті [орнатылғанын](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) тексеріп, жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Альт Сервер 10 ОС бейнесін [жүктеп алыңыз](http://ftp.altlinux.org/pub/distributions/ALTLinux/p10/images/cloud/x86_64/) локальды түрде (`alt-p10-cloud-x86_64.qcow2` файлы).

## 1. Бейнені RAW форматына түрлендіріңіз {params[number=1.2;position=prefix;anchor=iaas-packer-convert-image]}

`qemu-img` утилитасын қолданыңыз:

1. Бұрын жасалмаса, `qemu-img` орнатыңыз:

   <tabs>
   <tablist>
   <tab>RHEL/Centos</tab>
   <tab>Ubuntu</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo yum install qemu-img
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo apt install qemu-utils
   ```

   
   
   </tabpanel>
   </tabs>

1. Файлды түрлендіруді мына командамен іске қосыңыз:

   ```console
   qemu-img convert -f qcow2 -O raw alt-p10-cloud-x86_64.qcow2 alt-p10-cloud-x86_64.raw
   ```

   Түрлендіру командасының синтаксисі [QEMU ресми құжаттамасында](https://www.qemu.org/docs/master/tools/qemu-img.html) келтірілген.

## 2. Базалық образды бұлтқа жүктеңіз {params[number=1.3;position=prefix;anchor=iaas-packer-download-base-image]}

Образды [нұсқаулық бойынша](../../instructions/images/images-manage#iaas-images-manage-import) импорттаңыз.

## 3. Packer конфигурациялық файлын жасаңыз {params[number=1.4;position=prefix;anchor=iaas-packer-create-config-file]}

1. Желілерді іздеу командасын орындап, қажетті сыртқы желінің идентификаторын көшіріңіз:

   ```console
   openstack network list
   ```

1. Образдарды іздеу командасын орындап, қажетті образдың идентификаторын көшіріңіз:

   ```console
   openstack image list
   ```

1. Алынған мәндерді айнымалыларға жазыңыз:

   ```console
   export NETWORK_ID=<ID_СЕТИ>
   export SOURCE_IMAGE=<ID_ОБРАЗА>
   ```

   Мұнда:

   - `<ID_СЕТИ>` — алдыңғы қадамда алынған сыртқы желінің идентификаторы.
   - `<ID_ОБРАЗА>` — алдыңғы қадамда алынған образдың идентификаторы.

1. Жаңа ВМ образды үшін қалаған конфигурация шаблонын таңдаңыз.

   <info>

   
   Өзекті конфигурация шаблондары VK Cloud жеке кабинетінің [ВМ жасау бетінде](https://kz.cloud.vk.kz/app/services/infra/servers/add) **Виртуалды машина түрі** тізімінде ұсынылған.
   

   </info>

1. `altlinux.pkr.hcl` файлын жасаңыз. `flavor` параметріне таңдалған конфигурация шаблонының атауын көрсетіңіз.

   <details>
   <summary>altlinux.pkr.hcl</summary>


   ```hcl
   variable "network_id" {
     type = string
     default = "${env("NETWORK_ID")}"
     validation {
       condition     = length(var.network_id) > 0
       error_message = <<EOF
   The NETWORK_ID environment variable must be set.
   EOF
     }
   }

   variable "source_image" {
     type = string
     default = "${env("SOURCE_IMAGE")}"
     validation {
       condition     = length(var.source_image) > 0
       error_message = <<EOF
   The SOURCE_IMAGE environment variable must be set.
   EOF
     }
   }

   source "openstack" "altlinux" {
     flavor       = "<ШАБЛОН_КОНФИГУРАЦИИ_ВМ>"
     image_name   = "Alt-Linux-P10"
     source_image = "${var.source_image}"
     config_drive            = "true"
     networks = ["${var.network_id}"]
     security_groups = ["default-sprut", "ssh"]
     ssh_username = "altlinux"
     use_blockstorage_volume = "true"
     volume_availability_zone = "MS1"
   }

   build {
     sources = ["source.openstack.altlinux"]
     provisioner "shell" {
       execute_command = "sudo {{ .Path }}"
       inline = [
         "apt-get update",
         "apt-get install -y irqbalance bash-completion bind-utils qemu-guest-agent cloud-utils-growpart",
         "systemctl enable qemu-guest-agent"
         ]
     }
   }
   ```

   <info>

   
   ВМ жасағанда диск жасалуы тиіс қолжетімділік аймағын көрсетіңіз. Конфигурациялық файл синтаксисі туралы толық ақпарат [Packer ресми құжаттамасында](https://developer.hashicorp.com/packer/docs/templates/hcl_templates) бар.
   

   </info>

   
   </details>

1. Жасалған конфигурацияны мына командамен тексеріңіз:

   ```console
   packer validate altlinux.pkr.hcl
   ```

## 4. Дайындалған образды бұлтқа жүктеңіз {params[number=1.5;position=prefix;anchor=iaas-packer-download-prepare-image]}

1. Команда арқылы образ жасауды іске қосыңыз:

   ```console
   packer build altlinux.pkr.hcl
   ```

1. Сәтті жүктеу туралы хабар пайда болғанша күтіңіз:

   ```console
   ==> Builds finished. The artifacts of successful builds are:
   --> openstack.altlinux: An image was created: c6320138-035f-40d8-XXXX-e814edb2ce5f
   ```

1. `c6320138-035f-40d8-XXXX-e814edb2ce5f` идентификаторын жазып алыңыз — ол келесі қадамда қажет болады.

## 5. Образты баптауды аяқтаңыз {params[number=1.6;position=prefix;anchor=iaas-packer-settings-end]}

1. Жасалған образға келесі команданың көмегімен [метатегтерді](../../../../computing/iaas/instructions/images/image-metadata#iaas-image-metadata) орнатыңыз:

   ```console
   openstack image set \
       --property hw_qemu_guest_agent=True \
       --property os_require_quiesce=yes \
       --property mcs_name='Alt Linux 10' \
       c6320138-035f-40d8-XXXX-e814edb2ce5f
   ```
   [4-қадамда](#iaas-packer-download-prepare-image) көшірілген идентификаторды пайдаланыңыз.

1. Образтың дұрыс көрсетілетініне көз жеткізіңіз.

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   <tab>OpenStack CLI</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. **Бұлтты есептеулер** → **Образтар** бөліміне өтіңіз.
   1. Образты тізімнен тауып, оны басыңыз. Образ беті ашылады.

   Образ ВМ жасаған кезде де қолжетімді болады.

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack image show c6320138-035f-40d8-XXXX-e814edb2ce5f
   ```

   Команданы орындау нәтижесі:

   ```console
   +------------------+------------------------------------------------------+
   | Field            | Value                                                |
   +------------------+------------------------------------------------------+
   | checksum         | 896ea37e28d82a548cedf1e0aa92XXXX                     |
   | container_format | bare                                                 |
   | created_at       | 2023-03-29T14:06:44Z                                 |
   | disk_format      | raw                                                  |
   | file             | /v2/images/c6320138-035f-40d8-XXXX-e814edb2ce5f/file |
   | id               | c6320138-035f-40d8-XXXX-e814edb2ce5f                 |
   | min_disk         | 0                                                    |
   | min_ram          | 0                                                    |
   | name             | Alt-Linux-P10                             |
   | owner            | b5b7ffd4ef0547e5b222f44555dfXXXX                     |
   | properties       | base_image_ref='1a8aa332-d8ef-4c40-XXXX-cade8b59aea3', boot_roles='mcs_owner', direct_url='s3://user:key@h-int.icebox.q/images-b5b7ffd4ef0547e5b222f44555dfXXXX/c6320138-035f-40d8-XXXX-e814edb2ce5f', hw_qemu_guest_agent='True', image_location='snapshot', image_state='available', image_type='image', instance_uuid='f19e1e54-bce9-4c25-XXXX-e0f40e2cff14', is_ephemeral_root='True', locations='[{'url': 's3://user:key@h-int.icebox.q/images-b5b7ffd4ef0547e5b222f44555dfXXXX/c6320138-035f-40d8-XXXX-e814edb2ce5f', 'metadata': {}}]', mcs_name='Alt Linux 10', os_require_quiesce='True', owner_project_name='mcsXXXX', owner_specified.openstack.md5='XXXX', owner_specified.openstack.object='images/alt-p10-cloud-x86_64', owner_specified.openstack.sha256='XXXX', owner_user_name='test@vk.team', self='/v2/images/c6320138-035f-40d8-XXXX-e814edb2ce5f', store='s3', user_id='5f48556ef89444dbab8fa82669dXXXX' |
   | protected        | False                                                |
   | schema           | /v2/schemas/image                                    |
   | size             | 1653604352                                           |
   | status           | active                                               |
   | tags             |                                                      |
   | updated_at       | 2023-03-29T14:08:15Z                                 |
   | visibility       | private                                              |
   +------------------+------------------------------------------------------+
   ```
   

   
   
   </tabpanel>
   </tabs>

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.7;position=prefix;anchor=iaas-packer-image-delete]}

Егер образ енді қажет болмаса, оны [жойыңыз](../../instructions/images/images-manage#iaas-images-manage-delete).