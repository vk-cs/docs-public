# CUDA компоненттерін жою {params[number=1;position=prefix;anchor=gpu-instructions-cuda-uninstall]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<warn>



Орнатылған барлық CUDA компоненттерін толығымен жою орындалады.

</warn>

1. GPU бар ВМ-ге [қосылыңыз](../../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect).
1. Пакеттік менеджерден орнатылған CUDA компоненттерін жойыңыз:

   <tabs>
   <tablist>
   <tab>Ubuntu/Debian</tab>
   <tab>Red Hat Enterprise Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt remove --purge -y "*cuda*" "*cublas*" "*cufft*" "*cufile*" "*curand*" "*cusolver*" "*cusparse*" "*gds-tools*" "*npp*" "*nvjpeg*" "nsight*" "*nvvm*"
   sudo apt autoremove --purge -y
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf remove "cuda*" "*cublas*" "*cufft*" "*cufile*" "*curand*" "*cusolver*" "*cusparse*" "*gds-tools*" "*npp*" "*nvjpeg*" "nsight*" "*nvvm*"
   sudo dnf autoremove -y
   ```
   
   
   </tabpanel>
   </tabs>

1. Кеңейтілімі `*.run` файлынан орнатылған компоненттерді жою үшін `cuda-uninstaller` іске қосыңыз.

   ```console
   sudo /usr/local/cuda-*/bin/cuda-uninstaller 2>/dev/null || sudo cuda-uninstaller
   ```

   Егер бұрын кеңейтілімі `*.run` файлынан орнату орындалмаған болса, жою процесі іске қосылмайды. Бұдан кейінгі әрекеттер қажет емес.
