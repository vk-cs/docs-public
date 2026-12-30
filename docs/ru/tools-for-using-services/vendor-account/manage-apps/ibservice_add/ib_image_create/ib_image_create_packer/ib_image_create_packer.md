# Создание с помощью Packer {params[number=1;position=prefix;anchor=ib_image_create_packer]}

Чтобы создать образ сервиса с помощью Packer:

1. Установите Packer:

   1. Скачайте Packer с [официального зеркала VK Cloud](https://hashicorp-releases.mcs.mail.ru/packer/).
   1. Распакуйте архив и в переменной среды `Path` укажите путь к распакованному файлу.
   1. Выполните команду `packer`, чтобы убедиться в успешной установке Packer.

   Подробная инструкция приведена в [официальной документации Packer](https://developer.hashicorp.com/packer/tutorials/docker-get-started/get-started-install-cli).
1. [Установите](/ru/tools-for-using-services/cli/openstack-cli) OpenStack CLI и [пройдите аутентификацию](/ru/tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Скачайте базовый образ ОС, поддерживающий работу с облачными платформами.

   ОС должна удовлетворять [требованиям к образу сервиса](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/image_based#image_based_req_image).

   На [официальном сайте OpenStack](https://docs.openstack.org/image-guide/obtain-images.html) размещены ссылки на образы некоторых ОС, поддерживающих работу с облачными платформами.

   <info>

   

   Чтобы самостоятельно не загружать базовый образ в облачную платформу, используйте готовый из таблицы в разделе [Аргумент target_os](/ru/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_user_data#target_os). В этом случае сразу переходите к шагу конфигурации packer-файла.

   

   </info>
1. Конвертируйте базовый образ в формат `RAW`:

   1. Установите утилиту [qemu-img](https://www.qemu.org/docs/master/tools/qemu-img.html) на локальный компьютер.

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">Пример установки qemu-img для образов на базе RHEL (CentOS, AlmaLinux, Rocky Linux)</div>
      <div class="pp-caption-block__content">

      ```console
      sudo yum install qemu-img
      ```
      
      </div>
      </div>

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">Пример установки qemu-img для образов на базе Debian (Ubuntu)</div>
      <div class="pp-caption-block__content">

      ```console
      sudo apt install qemu-utils
      ```
      
      </div>
      </div>
   1. Выполните команду:

      ```console
      qemu-img convert -f qcow2 -O raw <INITIAL_IMAGE_NAME> <IMAGE_NAME>
      ```

      Здесь:

      * `<INITIAL_IMAGE_NAME>` — имя исходного базового образа. Например, `alt-p9-cloud-x86_64.qcow2`.
      * `<IMAGE_NAME>` — имя базового образа в формате `RAW`. Например, `alt-p9-cloud-x86_64.raw`.

1. Загрузите базовый образ в формате `RAW` в облачную платформу:

   ```console
   openstack image create --private --container-format bare --disk-format raw --property store=s3 --file <IMAGE_PATH> <IMAGE_NAME>
   ```

   Здесь:

   * `<IMAGE_PATH>` — путь к базовому образу.
   * `<IMAGE_NAME>` — имя базового образа в формате `RAW`.

      ID созданного образа будет отображаться в ЛК облачной платформы.

   Подробная инструкция приведена в разделе [Импорт образа](/ru/computing/iaas/instructions/images/images-manage#iaas-images-manage-import).
1. Сконфигурируйте packer-файл:

   1. В переменные окружения запишите ID сети и ID базового образа:

      ```console
      export NETWORK_ID=<NETWORK_ID>
      export SOURCE_IMAGE=<IMAGE_ID>
      ```

      Здесь:

      * `<NETWORK_ID>` — ID сети. Значение отображается в ЛК облачной платформы на странице со списком сетей.
      * `<IMAGE_ID>` — ID базового образа. Значение отображается в ЛК облачной платформы на странице со списком образов. Если используется готовый базовый образ, укажите ID из раздела [Аргумент target_os](/ru/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_user_data#target_os).

   1. Создайте файл `<FILE_NAME>.pkr.hcl`. Например, `altlinux.pkr.hcl`.
   1. В файле опишите конфигурацию ВМ, на базе которой будет создан образ сервиса (синтаксис — на [официальном сайте Packer](https://developer.hashicorp.com/packer/docs/templates/hcl_templates)).

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">Пример конфигурации ВМ с ОС Alt Linux P9 и развертыванием image-based приложения из плейбука Ansible</div>
      <div class="pp-caption-block__content">

      ```console
      # ID сети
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

      # ID базового образа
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

      # Создание ВМ из базового образа
      source "openstack" "altlinux" {
        flavor       = "STD3-2-6"
        image_name   = "Alt-Linux-P9-Starter-Kit"
        source_image = "${var.source_image}"
        config_drive            = "true"
        networks = ["${var.network_id}"]
        security_groups = ["default", "ssh"]
        ssh_username = "altlinux"
        use_blockstorage_volume = "true"
        volume_availability_zone = "MS1"
      }

      # Настройка ВМ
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
          provisioner "ansible" {
          playbook_file = "provision.yml"
          user          = "altlinux"
          sftp_command  = "/usr/libexec/openssh/sftp-server -e"
          use_proxy     = false
        }
      }
      ```
      
      </div>
      </div>

      <info>

      

      Если требуется отправлять метрики в сервис Cloud Monitoring, в конфигурации ВМ опишите установку агента мониторинга (подробнее — в разделе [Системные метрики ВМ](../../../ib_cloud_monitoring/ib_cloud_monitoring_vm)).

      

      </info>

      Имя пользователя ОС зависит от ОС. Список имен приведен в разделе [Подключение к ВМ Linux](/ru/computing/iaas/instructions/vm/vm-connect/vm-connect-nix).

      Имя группы безопасности по умолчанию зависит от типа SDN:

      * `default` — в проекте облачной платформы на базе OpenStack Neutron.
      * `default-sprut` — в проекте облачной платформы на базе Sprut.

         <info>

         

         Доступные группы безопасности посмотрите с помощью команды:

         ```console
         # openstack security group list
         ```

         

         </info>

   1. Проверьте созданную конфигурацию:

      ```console
      packer validate <FILE_NAME>.pkr.hcl
      ```

      Здесь `<FILE_NAME>.pkr.hcl` — имя packer-файла.

1. Создайте образ сервиса в облачной платформе:

   1. Запустите создание образа сервиса:

      ```console
      packer build <PACKER_FILE>
      ```

      Здесь `<PACKER_FILE>` — имя packer-файла.
   1. Дождитесь появления сообщения об успешном создании. В сообщении будет указан ID образа сервиса.

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">Пример сообщения об успешном создании образа сервиса</div>
      <div class="pp-caption-block__content">

      ```console
      ==> Builds finished. The artifacts of successful builds are:
      --> openstack.altlinux: An image was created: c6320138-035f-40d8-XXXX-e814edb2ce5f
      ```
      
      </div>
      </div>

      Здесь `c6320138-035f-40d8-XXXX-e814edb2ce5f` — ID образа сервиса.
   1. Убедитесь, что образ сервиса отображается в ЛК облачной платформы.
