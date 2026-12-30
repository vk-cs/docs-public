# Лицензиялау токенін баптаумен бірге Windows-жүйесіне арналған vGPU драйверін орнату {params[number=1;position=prefix;anchor=gpu-instructions-driver-install-vgpu-windows]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<info>


VK Cloud компаниясының vGPU-ге арналған арнайы Windows-бейнесінен [жасалған](../../../../iaas/instructions/vm/vm-create#iaas-vm-create) ВМ үшін бірінші іске қосу кезінде бір рет ВМ-ге [қосылып](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win), оны қайта іске қосу vGPU-дің барлық драйверлері мен қызметтерін толық инициализациялау үшін жеткілікті. vGPU драйверін бөлек орнатудың және лицензиялау токенін баптаудың қажеті жоқ.

</info>

Нұсқаулықты орындағаннан кейін vGPU драйвері орнатылады, ал лицензиялау токені бапталады.

vGPU драйвері жаңартуды қолдамайды. Оның нұсқасын өзгерту үшін алдымен оны [жойыңыз](../../driver-uninstall#gpu-instructions-driver-uninstall-vgpu-windows), содан кейін осы нұсқаулықтың қадамдарын қайтадан орындап, оны қайта орнатыңыз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=gpu-instructions-driver-install-vgpu-windows-preparation]}

1. ВМ-ыңыздың конфигурация түрін тексеріңіз:

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. **Бұлттық есептеулер** → **Виртуалды машиналар** бөліміне өтіңіз.
   1. Шыққан тізімнен vGPU драйверін орнату қажет ВМ-ды табыңыз. **Түрі** бағанында [vGPU конфигурациясының шаблоны](../../../concepts/about#gpu-about-vgpu-flavors) көрсетілгеніне көз жеткізіңіз.

1. ВМ-ды бұрын жасалмаған болса, сыртқы желіге [қосыңыз](../../../../iaas/instructions/vm/vm-add-net#iaas-vm-add-net-connect).
1. vGPU бар ВМ-ге [қосылыңыз](../../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect).

## 1. vGPU драйверін орнатыңыз {params[number=1.2;position=prefix;anchor=gpu-instructions-vgpu-windows-install]}

1. NVIDIA® GRID драйверін [жүктеп алыңыз](https://hub.mcs.mail.ru/repository/gpu-drivers-raw/bin/nvidia/guest-drivers/latest/vgpu_driver_windows.exe).
1. Файлды іске қосып, орнатушының нұсқауларын орындаңыз.

   <warn>

   
   Драйверді орнатқаннан кейін ВМ-ды басқару үшін VNC-консоль қолжетімсіз болады. Одан әрі жұмыс істеу үшін RDP-қосылымды пайдаланыңыз немесе қашықтан басқаруға арналған балама бағдарламалық қамтылымды орнатыңыз.
   

   </warn>

1. ВМ-ды қайта іске қосыңыз.
1. (Опционалды) Драйвердің жұмысқа қабілеттілігін тексеріңіз:

   1. WIN + X пернелер тіркесімін басыңыз.
   1. **Диспетчер устройств** тармағын таңдаңыз.
   1. **Видеоадаптеры** тармағын екі рет басыңыз.
   1. GPU құрылғысы көрсетіліп тұрғанына көз жеткізіңіз.
   1. Командалық жолда немесе PowerShell-де команданы орындаңыз:

      ```shell
      nvidia-smi
      ```

      Драйвер дұрыс жұмыс істесе, шығыста конфигурацияңыздың vGPU-і болады.

## 2. Лицензиялау токенін баптаңыз {params[number=1.3;position=prefix;anchor=gpu-instructions-vgpu-windows-token]}

1. Лицензиялау скриптін [жүктеп алып](https://hub.mcs.mail.ru/repository/gpu-drivers-raw/bin/nvidia/nvidia-token-fetcher/latest/nvidia_token_fetcher.exe), іске қосыңыз.

   Командалық интерфейсі бар терезе шығады, ол дерлік бірден жабылады. Осымен скрипттің жұмысы аяқталады.

1. Командалық жол немесе PowerShell көмегімен лицензиялау баптауларын тексеріңіз:

   1. Лицензиялау токенінің файлы бар-жоғын тексеріңіз:

      ```shell
      dir "C:\Program Files\NVIDIA Corporation\vGPU Licensing\ClientConfigToken\"
      ```

   1. `nvidia-smi` командасынан ақпарат сұраңыз:

      ```shell
      nvidia-smi -q
      ```

   1. `vGPU Software Licensed Product` бөліміндегі `License Status` мәні `Licensed` болатынына көз жеткізіңіз.

1. (Опционалды) Жүйе іске қосылған кезде лицензиялау токенін автоматты тексеруді баптаңыз.

   Автоматтандыруды [Cloudbase-Init](https://cloudbase.it/cloudbase-init/) арқылы немесе Windows ОЖ-нің кірістірілген автоматты іске қосу тетігі арқылы баптауға болады.

   <tabs>
   <tablist>
   <tab>Cloudbase-Init</tab>
   <tab>Автоматты іске қосу</tab>
   </tablist>
   <tabpanel>
   
   

   1. Скрипт файлын арнайы директорияға көшіріңіз:

      ```plaintext
      C:\Program Files\Cloudbase Solutions\Cloudbase-Init\LocalScripts
      ```

   1. Мәтіндік редакторда `cloudbase-init.conf` конфигурация файлын ашыңыз:

      ```plaintext
      C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\cloudbase-init.conf
      ```

   1. `plugins` өрісінде жергілікті скрипттер плагині бар-жоғын тексеріңіз:

      ```plaintext
      plugins = cloudbaseinit.plugins.windows.localscripts.LocalScriptsPlugin
      ```

      Егер ол жоқ болса, қосыңыз. Плагиндер бірнешеу болса, оларды үтірмен бөліп тізіңіз.

   1. Файлды сақтап, `cloudbase-init` қызметін қайта іске қосыңыз. Ол үшін командалық жолда немесе PowerShell-де командаларды орындаңыз:

      ```shell
      net stop cloudbase-init
      net start cloudbase-init
      ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Файлды қолжетімді жерге сақтаңыз. Мысал:

      ```plaintext
      C:\NVIDIA Token
      ```

   1. Скрипт файлын тінтуірдің оң жақ түймешігімен басып, **Создать ярлык** тармағын таңдаңыз.

      `<ФАЙЛ_АТАУЫ> - ярлык` форматындағы атауы бар файл жасалады.

   1. Алынған жарлықты директорияға көшіріңіз:

      ```plaintext
      C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup
      ```

   
   
   </tabpanel>
   </tabs>
