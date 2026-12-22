# Удаление драйвера GPU/vGPU {params[number=1;position=prefix;anchor=gpu-instructions-driver-uninstall]}

## Удаление Linux-драйвера GPU {params[number=1.1;position=prefix;anchor=gpu-instructions-driver-uninstall-gpu-linux]}

1. [Подключитесь](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) к ВМ с GPU.
1. Удалите драйвер и его зависимости из пакетного менеджера:

   <tabs>
   <tablist>
   <tab>Ubuntu/Debian</tab>
   <tab>Red Hat Enterprise Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt purge cuda-drivers 'nvidia-driver-*' 'libnvidia-*' 'nvidia-utils-*' 'nvidia-dkms-*' 'nvidia-kernel-*'  'xserver-xorg-video-nvidia*' 'nvidia-settings'
   sudo apt autoremove --purge
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf remove 'nvidia-driver*' 'nvidia-kmod*' 'cuda-drivers*' 'akmod-nvidia*' 'kmod-nvidia*' 'xorg-x11-drv-nvidia*' 'nvidia-settings' 'nvidia-persistenced' 'nvidia-modprobe' 'nvidia-xconfig'
   sudo dnf autoremove
   ```
   
   
   </tabpanel>
   </tabs>

1. Запустите `nvidia-uninstall` или `nvidia-installer --uninstall`. 

   ```console
   sudo /usr/bin/nvidia-uninstall 2>/dev/null || sudo /usr/bin/nvidia-installer --uninstall
   ```

   Если ранее в системе был установлен драйвер из файла с расширением `*.run`, запустится его удаление. В противном случае будет ошибка `No such file or directory`, которая указывает на отсутствие драйвера установленного из файла с расширением `*.run`. Дальнейшие действия не требуются.

1. Перезагрузите ВМ.

## Удаление Linux-драйвера vGPU {params[number=1.2;position=prefix;anchor=gpu-instructions-driver-uninstall-vgpu-linux]}

1. [Подключитесь](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) к ВМ с vGPU.
1. Удалите драйвер:

   ```console
   sudo /usr/bin/nvidia-uninstall 2>/dev/null || sudo /usr/bin/nvidia-installer --uninstall
   ```

1. Перезагрузите ВМ.

## Удаление Windows-драйвера GPU/vGPU {params[number=1.3;position=prefix;anchor=gpu-instructions-driver-uninstall-vgpu-windows]}

1. [Подключитесь](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) к ВМ с vGPU.
1. Нажмите сочетание клавиш WIN + X.
1. Введите `appwiz.cpl` и нажмите ENTER.
1. Удалите все компоненты от издателя `NVIDIA Corporation`.
1. Перезагрузите ВМ.
