# Проблема с лицензиями RDS {params[number=1;position=prefix;anchor=iaas-vm-lic-problem]}

При подключении к ВМ по [RDS](../../../../computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds) появляется информационное окно о проблеме с лицензированием и о прекращении сеанса через 60 минут.

Проблема может возникать, если в групповых политиках неверно выставлен [тип лицензии](../../../../computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds) клиентского доступа.

### Решение {params[anchor=iaas-vm-lic-problem-decision]}

Измените тип лицензии клиентского доступа в групповых политиках:


1. Отредактируйте групповую политику, которая конфигурирует тип лицензирования удаленных рабочих столов:

   1. Подключитесь к RDS-серверу.
   1. Откройте редактор групповых политик:

      1. Нажмите правой кнопкой мыши **Start** и выберите **Run**.
      1. Введите `gpedit.msc` и нажмите **ОК**.

   1. Перейдите в **Computer Configuration** → **Administrative Templates** → **Windows Components** → **Remote Desktop Services** → **Remote Desktop Session Host** → **Licensing**.
   1. Нажмите правой кнопкой мыши на политику **Set the Remote Desktop licensing mode** и выберите **Properties**.
   1. Измените тип политики на нужный: **Per Device** (на устройство) или **Per User** (на пользователя).
   1. Примените изменения.


1. Перезагрузите RDS-сервер.
1. Если проблема сохраняется, обратитесь в [техническую поддержку](/ru/contacts).