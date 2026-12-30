# Разделение тестовой и production-сред {params[number=1;position=prefix;anchor=dns-separate-test-prod]}

С помощью настройки DNS можно разделить тестовую и production-среды, что повышает стабильность инфраструктуры и упрощает управление. Далее на примере будет показано, как выделить тестовую среду в отдельную подзону DNS:

- Production-среда остается в основной DNS-зоне `example.com`.
- Тестовая среда размещается в подзоне `test.example.com`, которая делегирована на DNS-серверы VK Cloud.
- Ресурсные записи каждой среды создаются и управляются только в своей зоне.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=dns-separate-test-prod-prep]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Создайте](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-add) DNS-зону для production-среды, если она еще не создана.
1. Установите утилиту `dig` на ваш компьютер для проверки настройки DNS:

   <tabs>
   <tablist>
   <tab>Ubuntu, Debian</tab>
   <tab>Red Hat, CentOS, Fedora</tab>
   <tab>macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ sudo apt update && sudo apt install dnsutils
   ```
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   $ sudo yum install bind-utils
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Утилита `dig` встроена в систему и доступна через Терминал.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Используйте встроенную утилиту `nslookup` или установите BIND Tools:

   ```console
   choco install bind-toolsonly
   ```

   
   
   </tabpanel>
   </tabs>

   <info>

   
   Вы можете использовать другие утилиты для проверки настроек DNS. Команды проверки при этом будут отличаться.
   

   </info>

## 1. Создайте подзону {params[number=1.2;position=prefix;anchor=dns-separate-test-prod-subzone]}

[Создайте](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-subzone-add) подзону для тестовой среды, указав параметры:

- **Проект**: проект, в котором размещается DNS-зона production-среды.
- **DNS-зона**: `test.example.com`.
- **Контактный email**: почта администратора зоны.

Остальные параметры оставьте по умолчанию или настройте по необходимости.

## 2. Делегируйте управление подзоной {params[number=1.3;position=prefix;anchor=dns-separate-test-prod-delegate]}

[Создайте](../../../../networks/dns/instructions/publicdns/records#dns-records-add) в DNS-зоне `example.com` NS-записи, указав параметры:

- **Тип записи**: `NS`.
- **Имя**: `test`.
- **Значение**: адреса NS-серверов для зоны `example.com`, которые можно [посмотреть](../../../../networks/dns/instructions/publicdns/records#dns-records-list) в списке ресурсных записей.
  В этом примере: `ns1.mcs.mail.ru` — для первой записи, `ns2.mcs.mail.ru` — для второй записи.

Пример ресурсных записей в DNS-зоне `example.com` после делегирования управления подзоной:

```console
test   NS   ns1.mcs.mail.ru
test   NS   ns2.mcs.mail.ru
```

## 3. Настройте DNS для тестовой среды {params[number=1.4;position=prefix;anchor=dns-separate-test-prod-test]}

1. [Создайте](../../../../networks/dns/instructions/publicdns/records#dns-records-add) A-запись в подзоне `test.example.com`, указав параметры:

   - **Тип записи**: `A`.
   - **Имя**: `app`.
   - **IP-адрес**: IP-адрес тестового сервера.
   - **TTL**: оставьте по умолчанию или настройте по необходимости.

1. Создайте CNAME-запись в подзоне `test.example.com`, указав параметры:

   - **Тип записи**: `CNAME`.
   - **Имя**: `api`.
   - **Значение**: домен тестовых сервисов.
   - **TTL**: оставьте по умолчанию или настройте по необходимости.

1. (Опционально) Создайте в подзоне `test.example.com` [другие ресурсные записи](../../../../networks/dns/instructions/publicdns/records#dns-records-add), которые понадобятся для работы в тестовой среде. Например, с помощью записей MX и TXT можно определить тестовые почтовые серверы и их настройки.

Пример ресурсных записей в подзоне `test.example.com` после настройки DNS для тестовой среды:

```console
app   A   192.168.1.10
api   CNAME   app.test.example.com
```

В примере указан частный IP-адрес. Если ваш сервер доступен из интернета, используйте публичный IP.

## 4. Настройте DNS для production-среды {params[number=1.5;position=prefix;anchor=dns-separate-test-prod-prod]}

1. [Создайте](../../../../networks/dns/instructions/publicdns/records#dns-records-add) A-запись в DNS-зоне `example.com`, указав параметры:

   - **Тип записи**: `A`.
   - **Имя**: `app`.
   - **IP-адрес**: IP-адрес production-сервера.
   - **TTL**: оставьте по умолчанию или настройте по необходимости.

1. Создайте CNAME-запись в DNS-зоне `example.com`, указав параметры:

   - **Тип записи**: `CNAME`.
   - **Имя**: `api`.
   - **Значение**: домен production-сервисов.
   - **TTL**: оставьте по умолчанию или настройте по необходимости.

1. (Опционально) Создайте в DNS-зоне `example.com` [другие ресурсные записи](../../../../networks/dns/instructions/publicdns/records#dns-records-add), которые понадобятся для работы в production-среде. Например, с помощью записей MX и TXT можно определить почтовые серверы и их настройки.

1. [Удалите](../../../../networks/dns/instructions/publicdns/records#dns-records-delete) в зоне `example.com` ресурсные записи для тестовой среды, если они в ней есть.

Пример ресурсных записей в DNS-зоне `example.com` после настройки DNS для production-среды:

```console
app   A   83.166.234.101
api   CNAME   app.example.com
```

## 5. Проверьте настройки DNS {params[number=1.6;position=prefix;anchor=dns-separate-test-prod-check]}

1. Проверьте разрешение имен для тестовой среды:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ dig app.test.example.com +short
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   nslookup -type=A app.test.example.com
   ```

   
   
   </tabpanel>
   </tabs>

   В ответе вернется IP-адрес, который вы настроили в подзоне `test.example.com`. В этом примере: `192.168.1.10`.

1. Проверьте разрешение имен для production-среды:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ dig app.example.com +short
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   nslookup -type=A app.example.com
   ```

   
   
   </tabpanel>
   </tabs>

   В ответе вернется IP-адрес, который вы настроили в DNS-зоне `example.com`. В этом примере: `83.166.234.101`.

1. Проверьте делегирование подзоны:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ dig NS test.example.com +short
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   nslookup -type=ns test.example.com
   ```

   
   
   </tabpanel>
   </tabs>

   В ответе вернутся адреса NS-серверов для зоны `example.com`, которые можно [посмотреть](../../../../networks/dns/instructions/publicdns/records#dns-records-list) в списке ресурсных записей. В этом примере: `ns1.mcs.mail.ru` и `ns2.mcs.mail.ru`.

## Удалите неиспользуемые ресурсы {params[number=1.7;position=prefix;anchor=dns-separate-test-prod-delete]}

Если добавленные ресурсы вам больше не нужны, удалите их:

1. [Удалите](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-delete) подзону `test.example.com`.
1. [Удалите](../../../../networks/dns/instructions/publicdns/records#dns-records-delete) ненужные NS-записи в DNS-зоне `example.com`.