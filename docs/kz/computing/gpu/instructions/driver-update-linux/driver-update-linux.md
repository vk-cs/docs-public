# Linux-жүйесіне арналған GPU драйверін жаңарту {params[number=1;position=prefix;anchor=gpu-instructions-driver-update-linux]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<info>


Мақалада [GPU конфигурациясының шаблоны](../../concepts/about#gpu-about-flavors-model) бар ВМ үшін Linux-драйверін жаңарту сипатталған, [vGPU](../../concepts/vgpu#gpu-vgpu) үшін жаңарту қолдау көрсетілмейді.

vGPU драйверінің нұсқасын өзгерту үшін оны [жойып](../driver-uninstall#gpu-instructions-driver-uninstall), қайта [орнатыңыз](../driver-install#gpu-instructions-driver-install).

</info>

1. ВМ-ыңыздың конфигурация түрін тексеріңіз:

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. **Бұлттық есептеулер** → **Виртуалды машиналар** бөліміне өтіңіз.
   1. Шыққан тізімнен GPU драйверін жаңарту қажет ВМ-ды табыңыз. **Түрі** бағанында [бөлінген GPU конфигурациясының шаблоны](../../concepts/about#gpu-about-flavors-model) көрсетілгеніне көз жеткізіңіз.

1. GPU бар ВМ-ге [қосылыңыз](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect).
1. Орнатылған драйвер нұсқасын анықтаңыз:

   ```console
   /usr/bin/nvidia-smi --query-gpu=driver_version --format=csv,noheader| head -n1
   ```

   `No such file or directory` қатесі драйвердің орнатылмағанын білдіреді. [Linux-жүйесіне арналған GPU драйверін орнату](../driver-install/gpu-linux#gpu-instructions-driver-install-gpu-linux) бөліміне өтіңіз.

1. Драйверді орнату тәсілін анықтаңыз:

   <tabs>
   <tablist>
   <tab>Ubuntu/Debian</tab>
   <tab>Red Hat Enterprise Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   dpkg -S "$(command -v nvidia-smi)" 2>/dev/null
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   rpm -qf "$(command -v nvidia-smi)" 2>/dev/null
   ```
   
   
   </tabpanel>
   </tabs>

   Бос жауап `nvidia-smi` командасының пакеттік менеджеріңізбен байланысы жоқтығын білдіреді. Әдетте бұл драйвердің пакеттік менеджерсіз, өндіруші сайтындағы дайын `*.run` орнату пакетінің көмегімен орнатылғанын білдіреді.

   Нұсқаны жаңарту үшін драйверді қайта орнату қажет. Ол үшін алдымен драйверді [жойыңыз](../driver-uninstall#gpu-instructions-driver-uninstall-gpu-linux), содан кейін қайта [орнатыңыз](../driver-install/gpu-linux#gpu-instructions-driver-install-gpu-linux).

1. Жаңарту көзі мен жаңартуға қолжетімді нұсқаларды анықтаңыз:

   <tabs>
   <tablist>
   <tab>Ubuntu/Debian</tab>
   <tab>Red Hat Enterprise Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   apt-cache policy nvidia-driver-<ТАРМАҚ_НҰСҚАСЫ>
   ```

   `<ТАРМАҚ_НҰСҚАСЫ>` — `nvidia-smi` болуын тексеру кезінде алынған драйвердің мажорлық нұсқасының нөмірі. Мысалы, `550`.

   Команда сәтті орындалғанда шығыстағы `Candidate` немесе `Installed` өрістері `developer.download.nvidia.com`-нан басқа жүйелік немесе басқа сыртқы репозиторийлердегі нұсқаны көрсетсе, жаңартудың орнына NVIDIA CUDA репозиторийіне көшіп, драйверді қайта орнатқан жөн.

   Қайта орнату үшін алдымен драйверді [жойыңыз](../driver-uninstall#gpu-instructions-driver-uninstall-gpu-linux), содан кейін оны қайта [орнатыңыз](../driver-install/gpu-linux#gpu-instructions-driver-install-gpu-linux).

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Қазір қандай пакеттер орнатылғанын анықтаңыз:

      ```console
      rpm -qa | grep -iE 'nvidia|akmod|kmod'
      ```

   1. Бұл пакеттің қай көзден орнатылғанын анықтаңыз:

      ```console
      dnf repoquery --installed --info <ПАКЕТ>
      ```

      Мұнда `<ПАКЕТ>` — жоғарыдағы тізімнен алынған кез келген пакеттің атауы. Мысалы, `nvidia-driver-3:550.127.05-1.el9.x86_64`.

   1. Жаңарту қай көзден орнатылатынын тексеріңіз:

      ```console
      sudo dnf install --assumeno cuda-drivers
      ```

      Команда сәтті орындалғанда `cuda-drivers` пакеті үшін `Repository` бағанында `cuda-rhel<НҰСҚА>-x86_64`-тен өзгеше мән көрсетілсе, жаңартудың орнына NVIDIA CUDA репозиторийіне көшіп, драйверді қайта орнатқан жөн.

      Қайта орнату үшін алдымен драйверді [жойыңыз](../driver-uninstall#gpu-instructions-driver-uninstall-gpu-linux), содан кейін оны қайта [орнатыңыз](../driver-install/gpu-linux#gpu-instructions-driver-install-gpu-linux).

   
   
   </tabpanel>
   </tabs>

1. Драйверді жаңартыңыз:

   <tabs>
   <tablist>
   <tab>Ubuntu/Debian</tab>
   <tab>Red Hat Enterprise Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt install --only-upgrade -y cuda-driver-<ТАРМАҚ_НҰСҚАСЫ>
      ```

   Мұнда `<ТАРМАҚ_НҰСҚАСЫ>` — драйверді жаңарту қажет мажорлық нұсқаның нөмірі. Мысалы, `550`.

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf upgrade -y <ПАКЕТ>
   ```

   Мұнда `<ПАКЕТ>` — жоғарыда алынған тізімнен жаңарту қажет драйвер пакетінің атауы. Мысалы, `nvidia-driver-3:550.127.05-1.el9.x86_64`.

   
   
   </tabpanel>
   </tabs>
