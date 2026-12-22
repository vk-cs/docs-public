# Создание образа ВМ с ОС Windows {params[number=1;position=prefix;anchor=iaas-win-image]}

<info>


Список ОС Windows, для которых поддерживается миграция в VK Cloud, приведен в разделе об [операционных системах](../../../../computing/iaas/concepts/oper-system#iaas-oper-system).

</info>

Создание и загрузка образа ВМ в VK Cloud рассмотрены на примере ОС Windows Server 2016 редакции Standard. Для подготовки образа используется компьютер с ОС Windows 11 Pro. Все команды выполняются в консоли Windows PowerShell.

Требования к компьютеру, который используется для подготовки образа:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Компонент</th>
<th class="tableblock halign-left valign-top">Требования к компоненту</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Операционная система</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Windows 10/11 (кроме редакции Home), Windows Server 2012 R2 и выше</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процессор (CPU)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2–4 ядра с поддержкой технологии виртуализации (Intel VT-x или AMD-V)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оперативная память (RAM)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Минимум 8 ГБ для работы с виртуальными машинами и инструментами. Рекомендуется 16 ГБ и более для комфортной работы с образами Windows, особенно при использовании нескольких виртуальных машин</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дисковое пространство</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не менее 50 ГБ свободного места на диске для хранения образов Windows и временных файлов. Рекомендуется использовать SSD для более быстрой обработки файлов и создания образов</p></td>
</tr>
</tbody>
</table>

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=iaas-win-image-preparatory-steps]}

1. Скачайте установочный ISO-образ ОС Windows, для которого планируется миграция в VK Cloud. Рекомендуется использовать en-US версию образа.
1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

## 1. Подготовьте инструментарий {params[number=1.2;position=prefix;anchor=iaas-win-image-toolkit-prepare]}

1. Включите механизм виртуализации Hyper-V.

   1. Перейдите в панель управления компьютера. Для этого нажмите сочетание клавиш WIN+R, в открывшемся окне **Выполнить** введите `control` и нажмите кнопку **OK**.
   1. В панели управления выберите **Программы и компоненты**.
   1. В левом боковом меню выберите **Включение или отключение компонентов Windows**.
   1. Выберите с помощью флажка опцию **Hyper-V** и нажмите кнопку **ОК**.
   1. Перезапустите компьютер.

1. Убедитесь, что используется Windows PowerShell 5.1 или выше. Эта версия предустановлена, начиная с Windows 10/11 и Windows Server 2016. В предыдущих версиях ОС семейства Windows по умолчанию используется более старая версия.

   1. Проверьте текущую версию, выполнив в Windows PowerShell команду `$PSVersionTable.PSVersion` или `get-host`.
   1. Если версия ниже 5.1, установите [Windows Management Framework 5.1](https://aka.ms/wmf51download).

1. Установите набор инструментов Windows Assessment and Deployment Kit (ADK).

   1. Проверьте, установлен ли ADK. Для этого перейдите в панель управления в раздел **Программы и компоненты** и найдите программу **Windows Assessment and Deployment Kit**.
   1. Если этой программы нет, скачайте ADK с [официального сайта](https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install) и установите. Во время установки выберите с помощью флажков все компоненты, кроме **Windows Assessment Toolkit**.

1. [Скачайте](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/) драйверы VirtIO (KVM).

   Для сборки образов используются следующие версии драйверов virtio-win:

   - Windows Server 2012 R2 — 0.1.215, 
   - Windows Server 2016, 2019 и 2022 — 0.1.225, 
   - Windows Server 2025 — 0.1.285.

1. [Скачайте](https://github.com/cloudbase/windows-imaging-tools/archive/refs/heads/master.zip) архив репозитория Windows Imaging Tools — инструмента для автоматизации создания Windows-образов.
1. [Скачайте](https://github.com/cloudbase/WindowsUpdateCLI/archive/refs/heads/master.zip) архив репозитория WindowsUpdateCLI — модуля для управления обновлениями Windows.

## 2. Создайте внешний виртуальный коммутатор в Hyper-V {params[number=1.3;position=prefix;anchor=iaas-win-image-switch-create]}

Это позволит вашим виртуальным машинам, созданным из подготовленного образа, подключаться к интернету через физический сетевой адаптер.

1. Запустите Диспетчер Hyper-V. Для этого нажмите сочетание клавиш WIN+R, в открывшемся окне **Выполнить** введите `virtmgmt.msc` и нажмите кнопку **OK**.
1. В левом меню выберите имя вашего компьютера.
1. Справа в панели **Действия** выберите опцию **Диспетчер виртуальных коммутаторов**.
1. В окне **Диспетчер виртуальных коммутаторов** в левом меню выберите опцию **Создать виртуальный сетевой коммутатор**.
1. Выберите значение `Внешний` для типа коммутатора и нажмите кнопку **Создать виртуальный коммутатор**.
1. В поле **Имя** введите имя коммутатора — `external`.
1. Убедитесь, что в разделе **Тип подключения** выбрана внешняя сеть, и выберите из списка сетевой адаптер с доступом в интернет, например адаптер Ethernet или Wi-Fi вашего компьютера.
1. (Опционально) Чтобы разрешить ОС вашего компьютера также использовать этот адаптер, выберите опцию **Разрешить управляющей операционной системе предоставлять общий доступ к этому сетевому адаптеру**.
1. Примените внесенные изменения.
1. Если отобразится предупреждение о том, что эти изменения могут нарушить текущее сетевое подключение, согласитесь продолжить.
1. Завершите создание виртуального коммутатора, нажав кнопку **OK**.

## 3. Подготовьте конфигурацию Windows Imaging Tools {params[number=1.4;position=prefix;anchor=iaas-win-image-config-prepare]}

1. Распакуйте архив репозитория Windows Imaging Tools в корневую директорию диска `C:`. В результате будет создана директория `C:\windows-imaging-tools-master`.
1. Создайте в `C:\windows-imaging-tools-master` директории `ISO` и `IMG`. Директория `ISO` будет использоваться для ISO-файлов, `IMG` — для Windows-образа, который будет создан в результате выполнения инструкции.
1. Переместите ISO-файлы с установочным образом Windows и драйверами VirtIO в директорию `ISO`.
1. Перейдите в директорию `ISO`, нажмите правой кнопкой мыши на ISO-файл с установочным образом Windows и выберите из контекстного меню пункт **Подключить**.

   ISO-файл будет смонтирован как виртуальный диск. В проводнике Windows появится новый диск, например `E:`.

## 4. Подготовьте установочный WIM-файл ОС {params[number=1.5;position=prefix;anchor=iaas-win-image-file-prepare]}

Установочный ISO-образ Windows может содержать в себе несколько редакций операционной системы. Так как установка проходит в автоматическом режиме, заранее выберите нужную редакцию и экспортируйте ее в отдельный WIM-файл. Для этого:

1. Запустите Windows PowerShell от имени администратора.
1. Выведите список всех версий Windows с помощью команды:

   ```console
   Get-WindowsImage -ImagePath E:\sources\Install.wim
   ```

   Здесь `E:\sources\Install.wim` — полный путь на смонтированном виртуальном диске к WIM-файлу с доступными редакциями Windows.

   Появится список редакций с указанием их порядковых номеров в параметре `ImageIndex`:

   ```txt
   ImageIndex      : 1
   ImageName       : Windows Server 2016 Standard
   ImageDescription: Это рекомендуемый вариант. Он сокращает управление и обслуживание за счет установки только того, что требуется для большинства приложений и ролей сервера. Он не включает графический интерфейс пользователя, однако вы можете полностью управлять сервером локально или удаленно с помощью Windows PowerShell или других средств. См. раздел "Варианты установки Windows Server".
   ImageSize       : 9 146 079 566 bytes

   ImageIndex      : 2
   ImageName       : Windows Server 2016 Standard (возможности рабочего стола)
   ImageDescription: Этот вариант подходит, если нужен графический пользовательский интерфейс (например, для обеспечения обратной совместимости приложения, которое не может работать при установке основных серверных компонентов). Поддерживаются все роли и компоненты сервера. Подробнее: "Варианты установки Windows Server".
   ImageSize       : 15 219 002 744 bytes
   ```

1. Создайте директорию `Temp` в корневой директории диска `C:`.
1. Экспортируйте редакцию с `ImageIndex` = `1` с помощью команды:

   ```console
   dism `
   /export-image `
   /SourceImageFile:E:\sources\Install.wim `
   /SourceIndex:1 `
   /DestinationImageFile:C:\Temp\install.wim `
   /Compress:max `
   /CheckIntegrity
   ```

   Здесь:

   - `SourceIndex` — порядковый номер экспортируемой редакции.
   - `DestinationImageFile` — полный путь для сохранения экспортируемой редакции.

## 5. Соберите образ локально {params[number=1.6;position=prefix;anchor=iaas-win-image-locally-assemble]}

1. Перейдите в директорию `C:\windows-imaging-tools-master` и импортируйте модули со скриптами для автоматизации создания образа:

   ```console
   Import-Module .\WinImageBuilder.psm1
   Import-Module .\Config.psm1
   Import-Module .\UnattendResources\ini.psm1
   ```

1. Распакуйте архив репозитория WindowsUpdateCLI и перенесите содержимое директории `WindowsUpdateCLI-master` в `C:\windows-imaging-tools-master\UnattendResources\WindowsUpdates`.
1. Создайте конфигурационный файл `config.ini`:

   ```console
   $ConfigFilePath = ".\config.ini"
   New-WindowsImageConfig -ConfigFilePath $ConfigFilePath
   ```

1. Откройте созданный файл и отредактируйте параметры:

   ```ini
   wim_file_path=C:\Temp\install.wim
   image_name=Windows Server 2016 Standard
   image_path=C:\windows-imaging-tools-master\IMG\Win_Server_2016_img.raw
   virtual_disk_format=RAW
   image_type=KVM
   external_switch=external
   virtio_iso_path="C:\windows-imaging-tools-master\ISO\virtio-win.iso"
   time_zone="Russian Standard Time"
   install_qemu_ga=True
   install_updates=True
   purge_updates=False
   disk_layout=BIOS
   ```

   Здесь:

   - `wim_file_path` — полный путь к WIM-файлу выбранной ранее редакции ОС.
   - `image_name` — имя редакции ОС Windows. Должно совпадать со значением параметра `ImageName` для выбранной редакции ОС.
   - `image_path` — полный путь для сохранения создаваемого образа Windows.
   - `virtual_disk_format` — формат виртуального диска.
   - `image_type` — тип образа.
   - `external_switch` — имя ранее созданного виртуального коммутатора.
   - `virtio_iso_path` — полный путь к ISO-файлу с драйверами VirtIO.
   - `time_zone` — название нужной временной зоны. Узнайте названия зон с помощью команды `tzutil /l`.
   - `install_qemu_ga=True` — установка QEMU-агента.
   - `install_updates=True` — установка обновлений Windows при генерации образа.
   - `purge_updates=False` — запрет на очистку директории `WinSXS` после установки обновлений.
   - `disk_layout` — тип разметки диска.

   <info>

   
   VK Cloud поддерживает загрузочные диски, размеченные для загрузки ОС с помощью BIOS. Разметка для загрузки через UEFI не поддерживается.
   

   </info>

1. Запустите локальную сборку образа с помощью команды:

   ```console
   New-WindowsOnlineImage -ConfigFilePath $ConfigFilePath
   ```

1. Дождитесь завершения операции и убедитесь, что файл `C:\windows-imaging-tools-master\IMG\Win_Server_2016_img.raw` создан.

## 6. Импортируйте образ в VK Cloud {params[number=1.7;position=prefix;anchor=iaas-win-image-import]}

[Воспользуйтесь OpenStack CLI](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) для импорта образа:

```console
openstack image create \
    --progress \
    --private \
    --container-format bare \
    --disk-format raw \
    --file C:\windows-imaging-tools-master\IMG\Win_Server_2016_img.raw \
    --property store=s3 \
    --property hw_qemu_guest_agent=True \
    --property os_require_quiesce=yes \
    --property mcs:lic:mswinsrv=true \
    --property mcs_name='Windows Server 2016 Standard (en)' \
    --property os_admin_user='Admin' \
    --property os_type=windows \
    <ИМЯ_ОБРАЗА>
```
Замените <ИМЯ_ОБРАЗА> на актуальное. Аргументы вида `--property <КЛЮЧ>=<ЗНАЧЕНИЕ>` используются для присвоения образу [метатегов](../../../../computing/iaas/instructions/images/image-metadata#iaas-image-metadata).

<warn>


Если образ предназначен для ВМ с vGPU, добавьте в команду аргумент с метатегом `--property hw_video_model=none`. Иначе гипервизор эмулирует дополнительный видеоадаптер, который конфликтует с vGPU.

</warn>

Дождитесь завершения операции. После загрузки образа появится возможность [создавать ВМ](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) стандартными средствами VK Cloud.

## Удалите неиспользуемые ресурсы {params[number=1.8;position=prefix;anchor=iaas-win-image-delete]}

Если импортированный образ вам больше не нужен, [удалите его](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-delete).