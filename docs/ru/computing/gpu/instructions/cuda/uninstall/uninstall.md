# Удаление компонентов CUDA {params[number=1;position=prefix;anchor=gpu-instructions-cuda-uninstall]}

<warn>



Выполняется полное удаление всех установленных компонентов CUDA.

</warn>

1. [Подключитесь](../../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) к ВМ с GPU.
1. Удалите компоненты CUDA, установленные из пакетного менеджера:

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

1. Запустите `cuda-uninstaller`, чтобы удалить компоненты, установленные из файла с расширением `*.run`.

   ```console
   sudo /usr/local/cuda-*/bin/cuda-uninstaller 2>/dev/null || sudo cuda-uninstaller
   ```

   Если ранее не выполнялось установки из файла с расширением `*.run`, то процесс удаления не запустится. Дальнейшие действия не требуются.
