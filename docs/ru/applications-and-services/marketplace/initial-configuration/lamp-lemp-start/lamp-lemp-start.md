# Развертывание LAMP/LEMP {params[number=1;position=prefix;anchor=marketplace-lamp-lemp-start]}

LAMP/LEMP — это сервис для размещения PHP-приложений на одном сервере. Сервис развертывается на выделенной виртуальной машине в вашем проекте VK Cloud и включает веб-сервер (Apache или Nginx), PHP 8.0 с PHP-FPM и СУБД MariaDB.

Возможности сервиса LAMP/LEMP от VK Cloud:

- Выбор веб-сервера: Apache (LAMP) или Nginx (LEMP). PHP в обоих вариантах работает через общий PHP-FPM.
- Размещение PHP-приложений: файлы приложения размещаются в каталоге `/data/www/html`.
- База данных MariaDB: база данных и пользователь для вашего приложения создаются автоматически.
- HTTPS: при размещении с внешним IP-адресом доступ к сервису выполняется по HTTPS, сертификат выпускается и продлевается автоматически. Также можно подключить собственный домен.

При развертывании в VK Cloud дополнительно доступны:

- Резервное копирование: ежедневное копирование файлов сайта и дампа базы данных в [объектное хранилище](../../../../storage/s3/concepts/about#s3-concepts-about) с глубиной хранения 7 дней.
- Мониторинг: передача метрик виртуальной машины в сервис [Cloud Monitoring](../../../../monitoring-services/monitoring#monitoring).

<details>
<summary>Минимальные требования к инфраструктуре</summary>


* **vCPU**: 2.
* **RAM**: 4 ГБ.
* Размер дисков:

   * **Системный диск**: не менее 10 ГБ.
   * **Диск с данными**: не менее 5 ГБ.

* **Сеть**:

  * ВМ должна иметь доступ в интернет.
  * Приватный DNS должен быть отключен.
</details>

Используя сервис LAMP/LEMP, вы соглашаетесь с лицензионными соглашениями:

- [Marketplace VK Cloud](/ru/start/legal/offer/private-special-conditions/policy-marketplace)
- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- [Nginx License (BSD 2-Clause)](https://nginx.org/LICENSE)
- [PHP License 3.01](https://www.php.net/license/3_01.txt)
- [MariaDB License (GPL v2)](https://mariadb.com/kb/en/mariadb-license/)

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=marketplace-lamp-lemp-prep]}

Чтобы развернуть сервис LAMP/LEMP на ВМ в вашем проекте VK Cloud:

1. [Зарегистрируйтесь](../../../../intro/onboarding/account/create-account#onboarding-create-account) в VK Cloud и [перейдите](https://msk.cloud.vk.com/app) в личный кабинет.

1. Настройте сеть, чтобы иметь доступ к сервису из интернета:

   1. [Создайте](../../../../networks/vnet/instructions/net#vnet-net-add) сеть с доступом в интернет, если это еще не сделано.
   1. В [настройках подсети](../../../../networks/vnet/instructions/net#vnet-net-subnet-edit), где будет размещена ВМ, отключите опцию **Приватный DNS**.

## 1. Подключите сервис LAMP/LEMP {params[number=1.2;position=prefix;anchor=marketplace-lamp-lemp-start-connect]}

1. В [личном кабинете](https://msk.cloud.vk.com/app/) VK Cloud перейдите в раздел **Магазин приложений**.
1. На карточке сервиса **LAMP/LEMP** нажмите кнопку **Подробнее**.
1. На странице с описанием сервиса нажмите кнопку **Подключить**.
1. На шаге **Параметры сервера** укажите параметры:

   - **Название инстанса**: введите название инстанса сервиса. Используйте только латинские буквы, цифры или спецсимволы `-`, `_` и `.`.
   - **Веб-сервер**: выберите веб-сервер, который будет установлен на ВМ вместе с PHP 8.0 и PHP-FPM.

     - `lamp` — веб-сервер Apache.
     - `lemp` — веб-сервер Nginx.

     От выбора зависит имя сервиса в домене VK Cloud: `lamp-<ID>` или `lemp-<ID>`. Параметр задается при создании и не изменяется после развертывания.

   - Укажите, как будет размещен сервис:

     - `external` — с внешним IP-адресом, именем в домене вида `*.xaas.msk.bizmrg.com`, и HTTPS. Выберите этот тип размещения для доступа к ВМ с сервисом LAMP/LEMP из интернета.
     - `internal` — с доступом только из сети проекта VK Cloud по внутреннему IP-адресу.

     Параметр задается при создании и не изменяется после развертывания.

   - **Включить мониторинг**: включите опцию, чтобы автоматически отправлять в сервис [Cloud Monitoring](../../../../monitoring-services/monitoring#monitoring) метрики виртуальной машины, на которой развернут LAMP/LEMP. Эти метрики будут доступны в разделе **Мониторинг** личного кабинета.
   - **Сеть**: выберите сеть, где будет размещена ВМ с развернутым сервисом. Если вы указали тип размещения `external`, выберите ранее настроенную сеть с доступом в интернет и подсеть, для которой отключена опция **Приватный DNS**.
   - **Зона доступности**: выберите [зону доступности](../../../../start/concepts/architecture#architecture-az), где будет запущена ВМ.
   - **Тип виртуальной машины**: выберите [предустановленную конфигурацию ВМ](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor) в соответствии с вашей нагрузкой. Для пилотных сценариев достаточно конфигурации по умолчанию.
   - **Тип диска**: выберите [один из типов диска](../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-list) — `HDD`, `SSD` или `High-IOPS SSD`.
   - **Размер системного диска**: укажите размер системного диска ВМ в гигабайтах.
   - **Размер диска с данными**: укажите размер диска с данными в гигабайтах. На этом диске хранятся файлы сайта (каталог `/data/www/html`) и резервные копии (каталог `/data/backups`), поэтому выбирайте размер с учетом объема ваших файлов. Данные на диске сохраняются при обновлении сервиса.

1. Нажмите кнопку **Следующий шаг**.
1. На шаге **Параметры стека** укажите параметры:

   - **Имя базы данных MariaDB**: укажите имя базы данных, которая будет создана на сервере MariaDB при развертывании сервиса. В ней будут храниться данные вашего приложения.
   - **Имя пользователя MariaDB**: укажите имя пользователя, под которым приложение будет обращаться к созданной базе данных. Пароль пользователя генерируется автоматически и приходит в письме с данными для доступа.
   - **Включить резервное копирование на S3**: включите опцию, чтобы ежедневно создавать резервные копии файлов сайта и дампа базы данных в [объектном хранилище](../../../../storage/s3/concepts/about#s3-concepts-about) VK Cloud. Хранилище создается автоматически. Сохраняются последние 7 копий.

1. Нажмите кнопку **Следующий шаг**.
1. Ознакомьтесь со стоимостью инфраструктуры для развертывания сервиса и нажмите кнопку **Подключить тариф**.

   Начнется развертывание облачной инфраструктуры, и откроется страница свойств сервиса. Статус процесса будет отображаться также в разделе **Магазин приложений** → **Мои сервисы**.

   После успешного развертывания на вашу почту, привязанную к VK Cloud, придут сообщения:

   - уведомление со ссылкой на инстанс сервиса в личном кабинете VK Cloud;
   - письмо с одноразовой ссылкой на данные для доступа к сервису.

1. Перейдите по одноразовой ссылке из письма и сохраните данные для доступа к сервису:

   - `lamp_lemp_url` — адрес сервиса: `https://lamp-<ID>.xaas.msk.bizmrg.com` или `https://lemp-<ID>.xaas.msk.bizmrg.com` для размещения с типом `external`, `http://<ВНУТРЕННИЙ_IP>` — для размещения с типом `internal`;
   - `phpinfo_url` — адрес страницы `phpinfo()`;
   - `web_server` — выбранный веб-сервер (`lamp` или `lemp`);
   - `default_db_server` — имя сервера MariaDB;
   - `default_db_name` — имя базы данных;
   - `default_db_user` — имя пользователя базы данных;
   - `default_db_password` — пароль пользователя базы данных;
   - `keypair` — приватный ключ для подключения по SSH к ВМ, на которой развернут сервис;
   - `s3_backup` — идентификатор S3-бакета для резервных копий или `n/a`, если резервное копирование выключено;
   - `monitoring_enabled` — флаг включенного мониторинга.

   <info>

   
   Если данные для доступа утрачены, [сгенерируйте](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-update-access) новые.
   

   </info>

## 2. Проверьте работоспособность сервиса {params[number=1.3;position=prefix;anchor=marketplace-lamp-lemp-start-check]}

1. Откройте в браузере адрес из `lamp_lemp_url`. Должна отобразиться стартовая страница с названием выбранного веб-сервера, версией PHP и ссылкой на `phpinfo()`.

1. [Подключитесь](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) по SSH к ВМ, на которой развернут сервис, с пользователем `almalinux` и ключом `keypair` из письма:

   ```bash
   chmod 600 keypair
   ssh -i keypair almalinux@<ВНЕШНИЙ_IP>
   ```

   Здесь `<ВНЕШНИЙ_IP>` — внешний IP-адрес ВМ, на которой развернут сервис. Этот адрес можно [посмотреть](../../../../networks/vnet/instructions/ip/floating-ip/floating-ip#vnet-floating-ip-view) в разделе **Виртуальные сети → IP-адреса** на вкладке **Floating IP**  или в разделе **Облачные вычисления → Виртуальные машины** в свойствах ВМ на вкладке **Сети**.

1. Проверьте подключение к базе данных с параметрами из письма:

   ```bash
   mysql -h localhost -u <ИМЯ_ПОЛЬЗОВАТЕЛЯ_БД> -p'<ПАРОЛЬ_ПОЛЬЗОВАТЕЛЯ_БД>' <ИМЯ_БД>
   ```

   Здесь:

   - `<ИМЯ_ПОЛЬЗОВАТЕЛЯ_БД>` — значение `default_db_user`.
   - `<ПАРОЛЬ_ПОЛЬЗОВАТЕЛЯ_БД>` — значение `default_db_password`.
   - `<ИМЯ_БД>` — значение `default_db_name`.

   В результате откроется консоль MariaDB с приглашением `MariaDB [<ИМЯ_БД>]>`. Чтобы выйти из консоли, выполните команду `exit`.

   Пользователь базы данных имеет полные права только на базу данных, созданную при развертывании сервиса. Сервер MariaDB принимает подключения только с ВМ, на которой он развернут (`127.0.0.1`).

1. Проверьте состояние сервисов:

   ```bash
   sudo systemctl status <ВЕБ_СЕРВЕР> php-fpm mariadb
   ```

   Здесь `<ВЕБ_СЕРВЕР>` — `httpd` для `lamp` или `nginx` для `lemp`.

   В выводе команды у каждого сервиса должен быть статус `active (running)`.

1. (Опционально) Если сервис работает некорректно, просмотрите журналы ошибок:

   ```bash
   sudo tail -n 50 <ПУТЬ_К_ЖУРНАЛУ>
   ```

   Здесь `<ПУТЬ_К_ЖУРНАЛУ>` — путь к файлу журнала:

   - `/var/log/httpd/lamp_lemp-error.log` — журнал ошибок Apache (для `lamp`).
   - `/var/log/nginx/error.log` — журнал ошибок Nginx (для `lemp`).
   - `/var/log/php-fpm/www-error.log` — журнал ошибок PHP-FPM.

## 3. Разместите файлы приложения {params[number=1.4;position=prefix;anchor=marketplace-lamp-lemp-start-files]}

Разместите файлы приложения в каталоге `/data/www/html` вместо файла `index.php`:

```bash
scp -i keypair -r ./my-site/* almalinux@<ВНЕШНИЙ_IP>:/data/www/html/
```

Здесь `<ВНЕШНИЙ_IP>` — внешний IP-адрес ВМ, на которой развернут сервис.

Каталог `/var/www/html` — символическая ссылка на `/data/www/html`. Файл `index.php` стартовой страницы создается только при первом развертывании и не перезаписывается при обновлении сервиса.

## 4. (Опционально) Подключите собственный домен {params[number=1.5;position=prefix;anchor=marketplace-lamp-lemp-start-domain]}

По умолчанию сервис доступен по доменному имени VK Cloud (`lamp-<ID>` или `lemp-<ID>` в зоне `xaas.msk.bizmrg.com`), и TLS-сертификат для него выпускается и продлевается автоматически.

Собственный домен подключается вручную: DNS-запись создаете вы, TLS-сертификат для своего домена выпускаете и продлеваете тоже вы. Автоматическое продление, настроенное в сервисе, распространяется только на домен по умолчанию.

<info>


Собственный домен подключается только при размещении `external`. При `internal` у ВМ нет публичного IP-адреса, снаружи домен не будет доступен.

</info>

1. [Узнайте](../../../../networks/vnet/instructions/ip/floating-ip/floating-ip#vnet-floating-ip-view) внешний IP-адрес ВМ в разделе **Виртуальные сети** → **IP-адреса** на вкладке **Floating IP**  или в свойствах ВМ.
1. У своего DNS-провайдера создайте запись типа `A` для нужного имени, например `app.example.com`, указав внешний IP-адрес ВМ. Для проверки удобно задать небольшой TTL, например 300 секунд.
1. Дождитесь распространения записи:

   ```bash
   dig +short <ДОМЕН>
   ```

   Здесь `<ДОМЕН>` — имя, для которого вы создали запись `A`. Команда должна вернуть внешний IP-адрес ВМ.

1. Выпустите TLS-сертификат для своего домена. В образе уже установлен ACME-клиент `lego` (`/opt/lego/lego`) с каталогом данных `/data/lego`. Для проверки по HTTP-01 порт 80 должен быть свободен, поэтому веб-сервер останавливается на время выпуска сертификата.

   <tabs>
   <tablist>
   <tab>lego</tab>
   <tab>certbot для lamp (Apache)</tab>
   <tab>certbot для lemp (Nginx)</tab>
   </tablist>
   <tabpanel>
   
   

   ```bash
   sudo systemctl stop httpd nginx
   sudo /opt/lego/lego --accept-tos --path /data/lego --email <ПОЧТА> \
     --domains <ДОМЕН> --http run
   sudo chcon -R -t httpd_sys_content_t /data/lego/certificates
   sudo systemctl start <ВЕБ_СЕРВЕР>
   ```

   Здесь:

   - `<ПОЧТА>` — адрес электронной почты для регистрации в ACME.
   - `<ДОМЕН>` — ваш домен.
   - `<ВЕБ_СЕРВЕР>` — `httpd` для `lamp` или `nginx` для `lemp`.

   Сертификат и ключ появятся в файлах `/data/lego/certificates/<ДОМЕН>.crt` и `/data/lego/certificates/<ДОМЕН>.key`. Укажите их в конфигурации веб-сервера на следующем шаге.

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```bash
   sudo dnf install -y certbot python3-certbot-apache
   sudo certbot --apache -d <ДОМЕН>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```bash
   sudo dnf install -y certbot python3-certbot-nginx
   sudo certbot --nginx -d <ДОМЕН>
   ```

   
   
   </tabpanel>
   </tabs>

   `certbot` с плагином `--apache` или `--nginx` сам добавит домен и сертификат в конфигурацию веб-сервера и предложит настроить редирект на HTTPS. Если вы использовали `certbot`, пропустите следующий шаг.

1. (Опционально) Укажите новое имя и сертификат в конфигурации веб-сервера:

   <tabs>
   <tablist>
   <tab>lamp (Apache)</tab>
   <tab>lemp (Nginx)</tab>
   </tablist>
   <tabpanel>
   
   

   1. В файле `/etc/httpd/conf.d/lamp_lemp.conf` замените значение `ServerName` на свой домен.
   1. В файле `/etc/httpd/conf.d/ssl.conf` замените значение `ServerName` и пути `SSLCertificateFile` и `SSLCertificateKeyFile` на файлы сертификата для нового домена.
   1. Проверьте и примените конфигурацию:

      ```bash
      sudo httpd -t
      sudo systemctl restart httpd
      ```

      Команда `httpd -t` должна вернуть `Syntax OK`.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. В файле `/etc/nginx/nginx.conf` замените значение `server_name` в обоих блоках `server` на свой домен и укажите в `ssl_certificate` и `ssl_certificate_key` пути к файлам сертификата для нового домена.
   1. Проверьте и примените конфигурацию:

      ```bash
      sudo nginx -t
      sudo systemctl restart nginx
      ```

      Команда `nginx -t` должна сообщить, что синтаксис конфигурации корректен (`syntax is ok`) и проверка прошла успешно (`test is successful`).

   
   
   </tabpanel>
   </tabs>

1. Отключите таймер автоматического продления сертификата для домена по умолчанию, чтобы он не выполнял лишних действий. Таймер `lego-renewal.timer` перезапускает выбранный веб-сервер при работе:

   ```bash
   sudo systemctl disable --now lego-renewal.timer
   ```

1. Настройте продление сертификата для своего домена:

   <tabs>
   <tablist>
   <tab>certbot</tab>
   <tab>lego</tab>
   </tablist>
   <tabpanel>
   
   

   `certbot` сам создает таймер `certbot-renew.timer`. Проверьте, что таймер включен:

   ```bash
   systemctl list-timers | grep certbot
   ```

   В выводе должна появиться строка с `certbot-renew.timer` и временем следующего запуска.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Создайте свой `systemd`-таймер или задание `cron`, которое останавливает веб-сервер, выполняет `lego --http renew` и запускает веб-сервер обратно.

   
   
   </tabpanel>
   </tabs>

   <warn>

   
   Сертификаты, выпущенные для собственного домена, продлеваются только вашими средствами. Если продление не настроено, по истечении срока действия сертификата сайт перестанет открываться по HTTPS.
   

   </warn>

1. Проверьте результат:

   1. Проверьте ответ сайта:

      ```bash
      curl -I https://<ДОМЕН>
      ```

      Ответ должен содержать `HTTP/1.1 200 OK`.

   1. Проверьте сертификат:

      ```bash
      echo | openssl s_client -connect <ДОМЕН>:443 -servername <ДОМЕН> 2>/dev/null \
        | openssl x509 -noout -subject -dates
      ```

      В выводе в строке `subject` должен быть ваш домен, а дата `notAfter` должна быть в будущем.

<warn>


Конфигурация веб-сервера, PHP и сертификатов управляется сервисом и перезаписывается при обновлении инстанса: при изменении параметров и обновлении до новой версии. После обновления примените конфигурацию под собственный домен повторно. Файлы сайта в `/data/www/html` при обновлении сохраняются.

</warn>

## Узнайте больше о сервисе {params[number=1.6;position=prefix;anchor=marketplace-lamp-lemp-start-reference]}

1. Изучите расположение файлов и каталогов:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 33.3333%;">
   <col style="width: 66.6667%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Что</th>
   <th class="tableblock halign-left valign-top">Где</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Файлы сайта</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`/data/www/html`</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурация Apache</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`/etc/httpd/conf.d/lamp_lemp.conf`, `/etc/httpd/conf.d/ssl.conf`</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурация Nginx</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`/etc/nginx/nginx.conf`</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурация PHP</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`/etc/php.d/99-lamp-lemp.ini`, `/etc/php-fpm.d/www.conf`</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурация MariaDB</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`/etc/my.cnf.d/`, данные — `/var/lib/mysql`</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сертификаты</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`/data/lego/certificates`</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Резервные копии</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`/data/backups`</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Служебные журналы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`/var/log/httpd`, `/var/log/nginx`, `/var/log/php-fpm`, `/var/log/mariadb`</p></td>
   </tr>
   </tbody>
   </table>

1. Используйте следующие команды для перезапуска сервисов:

   ```bash
   sudo systemctl restart httpd
   sudo systemctl restart nginx
   sudo systemctl restart php-fpm
   sudo systemctl restart mariadb
   ```

   Здесь `httpd` используется для `lamp`, `nginx` — для `lemp`.

1. Получите больше информации о стеке LAMP/LEMP по ссылкам:

   - [Документация Apache HTTP Server](https://httpd.apache.org/docs/2.4/)
   - [Документация Nginx](https://nginx.org/ru/docs/)
   - [Документация PHP](https://www.php.net/manual/ru/)
   - [Документация PHP-FPM](https://www.php.net/manual/ru/install.fpm.php)
   - [Документация MariaDB](https://mariadb.com/kb/ru/documentation/)
   - [Использование lego](https://go-acme.github.io/lego/usage/cli/)
   - [Документация Cloud Monitoring](../../../../monitoring-services/monitoring#monitoring)
