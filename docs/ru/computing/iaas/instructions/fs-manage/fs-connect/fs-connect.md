# Подключение и отключение файлового хранилища {params[number=1;position=prefix;anchor=iaas-fs-connect]}

<!-- #todo на раздел есть ссылка в Руководстве администратора VK Private Cloud. -->

Подключение и отключение файловых хранилищ, запись и чтение данных доступны только на виртуальных машинах VK Cloud.

## Подключение файлового хранилища {params[number=1.1;position=prefix;anchor=iaas-fs-connect-mount]}

Способ подключения файлового хранилища зависит от операционной системы виртуальной машины, [Windows](#iaas-fs-connect-mount-windows) или [Linux](#iaas-fs-connect-mount-linux), и протокола, выбранного при создании хранилища.

### Windows {params[number=1.1.1;position=prefix;anchor=iaas-fs-connect-mount-windows]}

<tabs>
<tablist>
<tab>Протокол NFS</tab>
<tab>Протокол CIFS</tab>
</tablist>
<tabpanel>



Подключить файловое хранилище по протоколу NFS в Windows можно с помощью компонента Windows Server — Клиент для NFS.

1. [Подключитесь](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) к виртуальной машине VK Cloud.
1. Установите Клиент для NFS из интерфейса Диспетчера серверов или с помощью PowerShell:

   <tabs>
   <tablist>
   <tab>Диспетчер серверов</tab>
   <tab>PowerShell</tab>
   </tablist>
   <tabpanel>
   
   
        
   1. Откройте Диспетчер серверов и в меню **Управление** выберите **Добавить роли и компоненты**.
   1. Перейдите в раздел **Тип установки**, выберите опцию **Установка ролей и компонентов** и нажмите **Далее**.
   1. Перейдите в раздел **Компоненты**, выберите в списке **Клиент для NFS**.
   1. В том же списке раскройте опции **Средства удаленного администрирования серверов** → **Средства администрирования ролей** → **Средства файловых служб** и выберите **Службы для средств управления NFS**. Нажмите **Далее**.
   1. Проверьте, что выбраны все необходимые компоненты, и нажмите **Установить**.
   1. Дождитесь окончания установки и перезагрузите сервер.

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   1. Установите Клиент для NFS и службы для средств управления NFS:

      ```console
      Install-WindowsFeature NFS-Client, RSAT-NFS-Admin
      ```

   1. Дождитесь окончания установки и перезагрузите сервер.

   
   
   </tabpanel>
   </tabs>

1. Измените настройки клиента с помощью Диспетчера серверов:

   1. В меню **Средства** выберите **Службы для NFS**.
   1. Выберите **Клиент для NFS** и нажмите на значок **Отобразить окно свойств**.
   1. Задайте нужные настройки.

1. Подключите файловое хранилище:

   ```console
   mount <ТОЧКА_ПОДКЛЮЧЕНИЯ> <БУКВА_ДИСКА>:
   ```

   Здесь:

   - `<ТОЧКА_ПОДКЛЮЧЕНИЯ>` — адрес файлового хранилища. Чтобы узнать его, [посмотрите](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-info-view) информацию о файловом хранилище.
   - `<БУКВА_ДИСКА>` — заглавная латинская буква, которая не используется другими дисками.

</tabpanel>
<tabpanel>



1. [Подключитесь](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) к виртуальной машине VK Cloud.
1. Подключите файловое хранилище:

   ```console
   net use <БУКВА_ДИСКА>: <ТОЧКА_ПОДКЛЮЧЕНИЯ>
   ```
   
   Здесь:
   
   - `<ТОЧКА_ПОДКЛЮЧЕНИЯ>` — адрес файлового хранилища. Чтобы узнать его, [посмотрите](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-info-view) информацию о файловом хранилище.
   - `<БУКВА_ДИСКА>` — заглавная латинская буква, которая не используется другими дисками.

</tabpanel>
</tabs>

### Linux {params[number=1.1.2;position=prefix;anchor=iaas-fs-connect-mount-linux]}

<tabs>
<tablist>
<tab>Протокол NFS</tab>
<tab>Протокол CIFS</tab>
</tablist>
<tabpanel>



1. [Подключитесь](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) к виртуальной машине VK Cloud.
1. Установите пакет для работы с протоколом NFS:

   <tabs>
   <tablist>
   <tab>apt</tab>
   <tab>dnf</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt-get install nfs-common
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf install nfs-utils
   ```
   
   
   </tabpanel>
   </tabs>

1. Создайте директорию для монтирования хранилища:

   ```console
   mkdir <ИМЯ_ДИРЕКТОРИИ>
   ```

1. Подключите файловое хранилище:

   ```console
   mount -t nfs <ТОЧКА_ПОДКЛЮЧЕНИЯ> ./<ИМЯ_ДИРЕКТОРИИ>
   ```

   Здесь:

   - `<ТОЧКА_ПОДКЛЮЧЕНИЯ>` — адрес файлового хранилища. Чтобы узнать его, [посмотрите](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-info-view) информацию о файловом хранилище.
   - `<ИМЯ_ДИРЕКТОРИИ>` — имя директории, созданной ранее.

</tabpanel>
<tabpanel>



1. [Подключитесь](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) к виртуальной машине VK Cloud.
1. Установите пакет для работы с протоколом CIFS:

   <tabs>
   <tablist>
   <tab>apt</tab>
   <tab>dnf</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt install -y cifs-utils
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf install cifs-utils
   ```
   
   
   </tabpanel>
   </tabs>

1. Создайте директорию для монтирования хранилища:

   ```console
   mkdir <ИМЯ_ДИРЕКТОРИИ>
   ```

1. Подключите файловое хранилище:

   ```console
   sudo mount -o user=,password= -t cifs <ТОЧКА_ПОДКЛЮЧЕНИЯ> ./<ИМЯ_ДИРЕКТОРИИ>
   ```

   Здесь:

   - `<ТОЧКА_ПОДКЛЮЧЕНИЯ>` — адрес файлового хранилища. Чтобы узнать его, [посмотрите](../../../../../computing/iaas/instructions/fs-manage/fs-operations#iaas-fs-operations-info-view) информацию о файловом хранилище.
   - `<ИМЯ_ДИРЕКТОРИИ>` — имя директории, созданной ранее.

</tabpanel>
</tabs>

## Отключение файлового хранилища {params[number=1.2;position=prefix;anchor=iaas-fs-connect-unmount]}

Способ отключения файлового хранилища зависит от операционной системы виртуальной машины и протокола, выбранного при создании хранилища.

<tabs>
<tablist>
<tab>Windows</tab>
<tab>Linux</tab>
</tablist>
<tabpanel>



1. [Подключитесь](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) к виртуальной машине VK Cloud.
1. Отключите файловое хранилище, выполнив команду:

   <tabs>
   <tablist>
   <tab>Протокол NFS</tab>
   <tab>Протокол CIFS</tab>
   </tablist>
   <tabpanel>
   
   
   
   ```console
   umount <БУКВА_ДИСКА>:
   ```
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   net use <БУКВА_ДИСКА>: /delete
   ```
   
   
   
   </tabpanel>
   </tabs>

</tabpanel>
<tabpanel>



1. [Подключитесь](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) к виртуальной машине VK Cloud.
1. Отключите файловое хранилище, выполнив команду:

   <tabs>
   <tablist>
   <tab>Протоколы NFS/CIFS</tab>
   </tablist>
   <tabpanel>
   
   
   
   ```console
   sudo umount <ТОЧКА_МОНТИРОВАНИЯ>
   ```
   Здесь `<ТОЧКА_МОНТИРОВАНИЯ>` — директория, в которую монтировано файловое хранилище.
   
   
   </tabpanel>
   </tabs>

<info>


После перезагрузки ВМ система автоматически монтирует файловые хранилища, указанные в конфигурационном файле `/etc/fstab`. Чтобы этого не произошло, удалите из файла `/etc/fstab` запись об этом файловом хранилище.

</info>

</tabpanel>
</tabs>
