# Обновление Linux-драйвера GPU {params[number=1;position=prefix;anchor=gpu-instructions-driver-update-linux]}

<info>


В статье описано обновление Linux-драйвера для ВМ с [шаблоном конфигурации GPU](../../concepts/about#gpu-about-flavors-model), для [vGPU](../../concepts/vgpu#gpu-vgpu) обновление не поддерживается.

Чтобы изменить версию драйвера vGPU, [удалите](../driver-uninstall#gpu-instructions-driver-uninstall) его и заново [установите](../driver-install#gpu-instructions-driver-install).

</info>

1. Проверьте тип конфигурации вашей ВМ:

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. Перейдите в раздел **Облачные вычисления** → **Виртуальные машины**.
   1. В появившемся списке найдите ВМ, для которой необходимо обновить драйвер GPU. Убедитесь, что в столбце **Тип** указан [шаблон конфигурации выделенного GPU](../../concepts/about#gpu-about-flavors-model).

1. [Подключитесь](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) к ВМ с GPU.
1. Определите версию установленного драйвера:

   ```console
   /usr/bin/nvidia-smi --query-gpu=driver_version --format=csv,noheader| head -n1
   ```

   Ошибка `No such file or directory` означает, что драйвер не установлен. Перейдите в раздел [Установка Linux-драйвера GPU](../driver-install/gpu-linux#gpu-instructions-driver-install-gpu-linux).

1. Определите способ установки драйвера:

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

   Пустой ответ указывает на отсутствие связи команды `nvidia-smi` с вашим пакетным менеджером. Как правило, это означает, что драйвер был установлен без пакетного менеджера с помощью готового установочного пакета `*.run` с сайта производителя.

   Для обновления версии необходимо переустановить драйвер. Для этого сначала [удалите](../driver-uninstall#gpu-instructions-driver-uninstall-gpu-linux), а затем заново [установите](../driver-install/gpu-linux#gpu-instructions-driver-install-gpu-linux) драйвер.

1. Определите источник обновления и доступные для обновления версии:

   <tabs>
   <tablist>
   <tab>Ubuntu/Debian</tab>
   <tab>Red Hat Enterprise Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   apt-cache policy nvidia-driver-<ВЕРСИЯ_ВЕТКИ>
   ```

   `<ВЕРСИЯ_ВЕТКИ>` — номер мажорной версии драйвера, полученной при проверке наличия `nvidia-smi`. Например, `550`.

   Если при успешном выполнении команды в выводе поля `Candidate` или `Installed` указывают на версию из системных или других сторонних репозиториев, помимо `developer.download.nvidia.com`, вместо обновления рекомендуется переустановить драйвер с переходом на репозиторий NVIDIA CUDA.

   Для переустановки сначала [удалите](../driver-uninstall#gpu-instructions-driver-uninstall-gpu-linux) драйвер, затем [установите](../driver-install/gpu-linux#gpu-instructions-driver-install-gpu-linux) его повторно.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Узнайте, какие пакеты сейчас установлены:

      ```console
      rpm -qa | grep -iE 'nvidia|akmod|kmod'
      ```

   1. Определите, из какого источника этот пакет установлен:

      ```console
      dnf repoquery --installed --info <ПАКЕТ>
      ```

      Здесь `<ПАКЕТ>` — имя любого из пакетов, полученных из списка выше. Например, `nvidia-driver-3:550.127.05-1.el9.x86_64`.

   1. Проверьте, из какого источника будет установлено обновление:

      ```console
      sudo dnf install --assumeno cuda-drivers
      ```

      Если при успешном выполнении команды в столбце `Repository` для пакета `cuda-drivers` указано значение, отличное от `cuda-rhel<ВЕРСИЯ>-x86_64`, вместо обновления рекомендуется переустановить драйвер с переходом на репозиторий NVIDIA CUDA.

      Для переустановки сначала [удалите](../driver-uninstall#gpu-instructions-driver-uninstall-gpu-linux) драйвер, затем [установите](../driver-install/gpu-linux#gpu-instructions-driver-install-gpu-linux) его повторно.

   
   
   </tabpanel>
   </tabs>

1. Обновите драйвер:

   <tabs>
   <tablist>
   <tab>Ubuntu/Debian</tab>
   <tab>Red Hat Enterprise Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt install --only-upgrade -y cuda-driver-<ВЕРСИЯ_ВЕТКИ>
      ```

   Здесь `<ВЕРСИЯ_ВЕТКИ>` — номер мажорной версии драйвера, до которой необходимо обновить драйвер. Например, `550`.

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf upgrade -y <ПАКЕТ>
   ```

   Здесь `<ПАКЕТ>` — имя пакета драйвера для обновления из списка, полученного выше. Например, `nvidia-driver-3:550.127.05-1.el9.x86_64`.

   
   
   </tabpanel>
   </tabs>
