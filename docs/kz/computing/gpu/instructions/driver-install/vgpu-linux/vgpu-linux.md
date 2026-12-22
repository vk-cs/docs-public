# Лицензиялау токенін баптаумен бірге Linux-жүйесіне арналған vGPU драйверін орнату {params[number=1;position=prefix;anchor=gpu-instructions-driver-install-vgpu-linux]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<info>


VK Cloud компаниясының vGPU-ге арналған арнайы Linux-бейнесінен [жасалған](../../../../iaas/instructions/vm/vm-create#iaas-vm-create) ВМ үшін vGPU драйверін қосымша орнатудың және лицензиялау токенін баптаудың қажеті жоқ.

</info>

Нұсқаулықты орындағаннан кейін vGPU драйвері орнатылады, ал лицензиялау токені бапталады.

vGPU драйвері жаңартуды қолдамайды. Оның нұсқасын өзгерту үшін алдымен оны [жойыңыз](../../driver-uninstall#gpu-instructions-driver-uninstall-vgpu-linux), содан кейін осы нұсқаулықтың қадамдарын қайтадан орындап, оны қайта орнатыңыз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=gpu-instructions-driver-install-vgpu-linux-preparation]}

1. ВМ-ыңыздың конфигурация түрін тексеріңіз:

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. **Бұлттық есептеулер** → **Виртуалды машиналар** бөліміне өтіңіз.
   1. Шыққан тізімнен vGPU драйверін орнату қажет ВМ-ды табыңыз. **Түрі** бағанында [vGPU конфигурациясының шаблоны](../../../concepts/about#gpu-about-vgpu-flavors) көрсетілгеніне көз жеткізіңіз.

1. ВМ-ды бұрын жасалмаған болса, сыртқы желіге [қосыңыз](../../../../iaas/instructions/vm/vm-add-net#iaas-vm-add-net-connect).
1. vGPU бар ВМ-ге [қосылыңыз](../../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect).

## 1. vGPU драйверін орнатыңыз {params[number=1.2;position=prefix;anchor=gpu-instructions-vgpu-linux-install]}

1. vGPU драйвері орнатылған-орнатылмағанын тексеріңіз:

   ```console
   nvidia-smi --query-gpu=driver_version,virtualization.mode,virtualization.virtualized,name --format=csv,noheader
   ```

   Келесі нәтижелер мүмкін:

   - `No such file or directory` қатесі драйвердің орнатылмағанын білдіреді.
   - Команда шығысында драйвер нұсқасы көрсетіледі, ал виртуализация түрі vGPU ретінде көрсетіледі. Бұл драйвердің орнатылғанын және NVIDIA стегінің сәтті іске қосылғанын білдіреді. Бұдан кейінгі әрекеттер қажет емес.
   - `nvidia-smi` орындалады, бірақ команда шығысында `... couldn't communicate with the NVIDIA driver` қатесі шығады. Бұл драйвердің зақымдалғанын немесе оның дұрыс емес нұсқасы пайдаланылатынын білдіреді (мысалы, [бөлінген GPU](../../../concepts/about#gpu-about-flavors-model) үшін). Драйверді қайта орнату қажет, ол үшін алдымен оны [жойыңыз](../../driver-uninstall#gpu-instructions-driver-uninstall-vgpu-linux), содан кейін осы нұсқаулықтың қадамдарын қайтадан орындап, оны қайта орнатыңыз.

1. ОЖ-нің алдын ала баптауын орындаңыз:

   <tabs>
   <tablist>
   <tab>Ubuntu/Debian</tab>
   <tab>Red Hat Enterprise Linux</tab>
   </tablist>
   <tabpanel>
   
   

   1. (Опционалды) Үйлесімділік мәселелерін болдырмау үшін жүйелік компоненттерді жаңартып, ВМ-ды қайта іске қосыңыз.

      <warn>

      
      Компоненттермен бірге Linux ядросының нұсқасы да жаңаруы мүмкін. Егер ОЖ-де қазіргі ядро нұсқасын қажет ететін бағдарламалық қамтылым бұрыннан пайдаланылып жатса, бұл қадамды өткізіп жіберген жөн.
      

      </warn>

      Командаларды орындаңыз:

      ```shell
      sudo apt update &&
      sudo apt upgrade -y &&
      sudo reboot
      ```

   1. Драйверді орнату үшін қажетті қосымша пакеттерді орнатыңыз:

      ```shell
      sudo apt install -y build-essential dkms perl pkg-config libelf-dev linux-headers-$(uname -r)
      ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. (Опционалды) Үйлесімділік мәселелерін болдырмау үшін жүйелік компоненттерді жаңартып, ВМ-ды қайта іске қосыңыз.

      <warn>

      
      Компоненттермен бірге Linux ядросының нұсқасы да жаңаруы мүмкін. Егер ОЖ-де қазіргі ядро нұсқасын қажет ететін бағдарламалық қамтылым бұрыннан пайдаланылып жатса, бұл қадамды өткізіп жіберген жөн.
      

      </warn>

      Командаларды орындаңыз:

      ```shell
      sudo dnf update -y &&
      sudo reboot
      ```

   1. Драйверді орнату үшін қажетті қосымша пакеттерді орнатыңыз:

      ```shell
      sudo dnf -y install gcc make perl dkms pkgconf-pkg-config elfutils-libelf-devel "kernel-devel-uname-r == $(uname -r)" "kernel-headers-uname-r == $(uname -r)"
      ```

   
   
   </tabpanel>
   </tabs>

1. NVIDIA® GRID драйверін тәсілдердің бірімен жүктеп алыңыз:

   <tabs>
   <tablist>
   <tab>wget</tab>
   <tab>curl</tab>
   </tablist>
   <tabpanel>
   
   

   ```shell
   wget https://hub.mcs.mail.ru/repository/gpu-drivers-raw/bin/nvidia/guest-drivers/latest/vgpu_driver_linux.run
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```shell
   curl -O https://hub.mcs.mail.ru/repository/gpu-drivers-raw/bin/nvidia/guest-drivers/latest/vgpu_driver_linux.run
   ```

   
   
   </tabpanel>
   </tabs>

1. Жүктеп алынған файлға орындау құқығын беріңіз:

   ```shell
   chmod +x vgpu_driver_linux.run
   ```

1. Файлды іске қосып, орнатушының нұсқауларын орындаңыз:

   ```shell
   sudo ./vgpu_driver_linux.run
   ```

1. ВМ-ды қайта іске қосыңыз.

## 2. Лицензиялау токенін баптаңыз {params[number=1.3;position=prefix;anchor=gpu-instructions-vgpu-linux-token]}

1. Лицензиялау скриптін тәсілдердің бірімен жүктеп алыңыз:

   <tabs>
   <tablist>
   <tab>wget</tab>
   <tab>curl</tab>
   </tablist>
   <tabpanel>
   
   

   ```shell
   wget https://hub.mcs.mail.ru/repository/gpu-drivers-raw/bin/nvidia/nvidia-token-fetcher/latest/nvidia_token_fetcher
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```shell
   curl -O https://hub.mcs.mail.ru/repository/gpu-drivers-raw/bin/nvidia/nvidia-token-fetcher/latest/nvidia_token_fetcher
   ```

   
   
   </tabpanel>
   </tabs>

1. Скриптке орындау құқығын беріңіз:

   ```shell
   chmod +x nvidia_token_fetcher
   ```

1. Скриптті іске қосыңыз:

   ```shell
   sudo ./nvidia_token_fetcher
   ```

1. Лицензиялау баптауларын тексеріңіз:

   1. Лицензиялау токенінің файлы бар-жоғын тексеріңіз:

      ```shell
      sudo ls /etc/nvidia/ClientConfigToken/
      ```

   1. Лицензия мәртебесін анықтаңыз:

      ```shell
      nvidia-smi -q | grep -i license
      ```

      Лицензиялау дұрыс бапталғандағы шығыс:

      ```shell
      vGPU Software Licensed Product
          License Status: Licensed
      ```

1. (Опционалды) Жүйе іске қосылған кезде лицензиялау токенін автоматты тексеруді баптаңыз.

   ВМ жасалған кезде [дайындалған OpenStack-бейнесі](https://docs.openstack.org/image-guide/obtain-images.html) пайдаланылған болса, автоматтандыруды [cloud-init](https://cloudinit.readthedocs.io/) арқылы баптауға болады. Сондай-ақ systemd мүмкіндіктерін пайдалануға болады.

   <tabs>
   <tablist>
   <tab>cloud-init-ге кіріктіру</tab>
   <tab>systemd үшін unit-файл жасау</tab>
   </tablist>
   <tabpanel>
   
   

   Скрипт файлын арнайы директорияға көшіріңіз:

   ```shell
   sudo cp nvidia_token_fetcher /var/lib/cloud/scripts/per-boot/
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Скрипт файлын жалпыға қолжетімді директорияда сақтаңыз:

      ```shell
      sudo cp nvidia_token_fetcher /usr/local/bin/
      ```

   1. systemd ішкі жүйесі үшін жаңа unit-файл жасаңыз. `nano` мәтіндік редакторына арналған мысал:

      ```shell
      sudo nano /etc/systemd/system/nvidia-token.service
      ```

      Командада `nano` орнына кез келген басқа редакторды, мысалы `vi`, пайдалануға болады.

   1. Мазмұнды файлға көшіріп, сақтаңыз:

      ```txt
      [Unit]
      Description=NVIDIA Licensing Script
      After=network.target

      [Service]
      Type=oneshot
      ExecStart=/usr/local/bin/nvidia_token_fetcher
      TimeoutStartSec=15
      RemainAfterExit=false

      [Install]
      WantedBy=multi-user.target
      ```

   1. Жүйе іске қосылғанда автоматты түрде іске қосылу үшін команданы орындаңыз:

      ```shell
      sudo systemctl enable nvidia-token.service
      ```

   
   
   </tabpanel>
   </tabs>
