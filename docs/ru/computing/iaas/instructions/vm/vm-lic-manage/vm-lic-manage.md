# Управление лицензиями Microsoft RDS {params[number=1;position=prefix;anchor=iaas-vm-lic-manage]}

По умолчанию после установки ОС Windows Server доступно только два одновременных подключения к виртуальной машине (консоль или RDP). Чтобы разрешить большее количество подключений, используйте [Remote Desktop Services](../../../../../computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds).

## Активация лицензий клиентского доступа {params[number=1.1;position=prefix;anchor=iaas-vm-lic-manage-activation]}

Обратитесь в [техническую поддержку](/ru/contacts) и укажите:


- [идентификатор проекта (PID)](../../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
- идентификатор ВМ с Microsoft Windows Server;
- нужное количество лицензий;
- параметры подключения к удаленному рабочему столу.

## Изменение количества лицензий клиентского доступа {params[number=1.2;position=prefix;anchor=iaas-vm-lic-manage-edit-licenses]}

Обратитесь в [техническую поддержку](/ru/contacts) и укажите:


- [идентификатор проекта (PID)](../../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
- идентификатор ВМ с Microsoft Windows Server;
- новое количество лицензий;
- параметры подключения к удаленному рабочему столу.

## Изменение типа лицензии клиентского доступа {params[number=1.3;position=prefix;anchor=iaas-vm-lic-manage-edit-type]}

<warn>


[Лицензии на пользователя](../../../../../computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds) доступны, только если RDS-сервер входит в домен Active Directory.

</warn>


1. Отредактируйте групповую политику, которая конфигурирует тип лицензирования удаленных рабочих столов:

   1. Подключитесь к RDS-серверу.
   1. Откройте редактор групповых политик:

      1. Нажмите правой кнопкой мыши **Start** и выберите **Run**.
      1. Введите `gpedit.msc` и нажмите **ОК**.

   1. Перейдите в **Computer Configuration** → **Administrative Templates** → **Windows Components** → **Remote Desktop Services** → **Remote Desktop Session Host** → **Licensing**.
   1. Нажмите правой кнопкой мыши на политику **Set the Remote Desktop licensing mode** и выберите **Properties**.
   1. Измените тип политики на нужный: **Per Device** (на устройство) или **Per User** (на пользователя).
   1. Примените изменения.


1. Обратитесь в [техническую поддержку](/ru/contacts) для изменения типа лицензий, указав данные:

   - [идентификатор проекта (PID)](../../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
   - идентификатор ВМ с Microsoft Windows Server;
   - параметры подключения к удаленному рабочему столу;
   - необходимый тип лицензий, соответствующий типу политики.

   Дождитесь, когда заявка будет обработана.

1. Перезагрузите RDS-сервер.