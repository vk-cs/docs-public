# Балансировка между распределенными площадками {params[number=1;position=prefix;anchor=dns-global-balancer]}

VK Cloud позволяет создавать отказоустойчивые приложения за счет геораспределенной архитектуры с использованием нескольких бэкенд-серверов, размещенных в разных дата-центрах ([зонах доступности](../../../../start/concepts/architecture#architecture-az)). В случае аварии в одной из зон доступности, инфраструктура автоматически перенаправляет трафик на работоспособные серверы в других дата-центрах, минимизируя простои.

Для реализации этой модели применяется механизм балансировки нагрузки на уровне DNS, который выполняет регулярные проверки доступности серверов и перенаправляет запросы к резервным серверам.

В этом примере три ВМ в разных зонах доступности будут объединены через группы балансировки сервиса DNS.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=dns-global-balancer-prep]}

1. Получите доступ к [DNS-балансировке](../../../../networks/dns/concepts/global-balancer#dns-global-balancer), обратившись в [техническую поддержку](/ru/contacts), если этого не было сделано ранее.
1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Выберите или [создайте](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) три ВМ с доступом в интернет в разных [зонах доступности](../../../../start/concepts/architecture#architecture-az).
1. Запишите внешние IP-адреса этих ВМ. В этом примере:

   - `83.166.234.101`;
   - `109.120.188.102`;
   - `217.16.23.103`.

1. Для созданных ВМ [разрешите](../../../../networks/vnet/instructions/secgroups#vnet-secgroups) входящий трафик с IP-адреса `169.254.169.100/32` на заданный порт. Это технический адрес VK Cloud для проверки доступности сервиса. Если правило группы безопасности ограничит доступ к порту ВМ с этого адреса, DNS-балансировка отметит ВМ как недоступную и не будет отправлять трафик на нее.
1. [Создайте](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-add) DNS-зону. В этом примере `example.dns.com`.
1. Зарегистрируйте ваш домен у доменного регистратора и делегируйте его на NS-серверы VK Cloud, если этого еще не сделано. Дождитесь обновления DNS-записей: обычно занимает 10–30 минут.
1. Установите утилиту `dig` на ваш компьютер для проверки работы DNS-балансировки:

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

   
   Вы можете использовать аналоги утилиты `dig` для проверки DNS-балансировки. Команды проверки при этом будут отличаться.
   

   </info>

## 1. Добавьте A-записи в DNS-зону {params[number=1.2;position=prefix;anchor=dns-global-balancer-a-records]}

В DNS-зоне [создайте](../../../../networks/dns/instructions/publicdns/records#dns-records-add) A-записи, соответствующие внешнему IP-адресу каждой добавленной ВМ.

## 2. Создайте группу балансировки {params[number=1.3;position=prefix;anchor=dns-global-balancer-group]}

1. Для DNS-зоны [создайте](../../../../networks/dns/instructions/publicdns/global-balancer#dns-global-balancer-add) группу балансировки с типом балансировки `Round Robin`.
1. В группу балансировки добавьте все A-записи, доступные в DNS-зоне:

   - для каждой записи выберите тип мониторинга `ICMP`;
   - остальные параметры оставьте по умолчанию.

## 3. Проверьте работу DNS-балансировки {params[number=1.4;position=prefix;anchor=dns-global-balancer-check]}

1. На компьютере выполните команду:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   for i in {1..100}; do dig www.example.dns.com  A @ns4.msc.mail.ru +short; done | sort | uniq -c
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   for i in {1..100}; do 
       nslookup -type=A www.example.dns.com ns4.msc.mail.ru | grep -A1 "Name:" | tail -1
   done | sort | uniq -c
   ```

   
   
   </tabpanel>
   </tabs>

   Ожидаемый ответ:

   ```bash
   33 83.166.234.101
   34 109.120.188.102
   33 217.16.23.103
   ```

   Здесь в начале строки указывается количество запросов, которые DNS-балансировка отправила к каждому серверу. Ответ показывает, что балансировка работает и пересылает запросы примерно по ровну между всеми доступными серверами (зонами доступности).

1. В личном кабинете [остановите](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) две из трех ВМ. Это имитирует отказ сервера или недоступность дата-центра.
1. На компьютере повторите команду:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   for i in {1..100}; do dig www.example.dns.com  A @ns4.msc.mail.ru +short; done | sort | uniq -c
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   for i in {1..100}; do 
       nslookup -type=A www.example.dns.com ns4.msc.mail.ru | grep -A1 "Name:" | tail -1
   done | sort | uniq -c
   ```

   
   
   </tabpanel>
   </tabs>

   Ожидаемый ответ:

   ```bash
   100 217.16.23.103
   ```

   Здесь ответ позывает, что DNS-балансировка отправляет все запросы на один сервер (зону доступности), потому что два других сервера недоступны.

## Удалите неиспользуемые ресурсы {params[number=1.5;position=prefix;anchor=dns-global-balancer-delete-source]}

Если добавленные ресурсы вам больше не нужны, удалите их:

1. [Удалите](../../../../networks/dns/instructions/publicdns/global-balancer#dns-global-balancer-delete) группу балансировки.
1. [Удалите](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-delete) DNS-зону.
1. [Удалите](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) ВМ.