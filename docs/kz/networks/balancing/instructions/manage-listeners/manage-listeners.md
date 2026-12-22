# Тыңдаушыларды басқару {params[number=1;position=prefix;anchor=balancing-manage-listeners]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Балансировщиктің [тыңдаушыларын](../../concepts/about#balancing-load-balancer-objects) басқаруға болады: қарау, қосу, өңдеу, өшіру және жою.

## Тыңдаушы туралы ақпаратты қарау {params[number=1.1;position=prefix;anchor=balancing-manage-listeners-list]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Тыңдаушылар тізімін шығарыңыз:

   ```console
   openstack loadbalancer listener list
   ```

   Тек бір балансировщиктің тыңдаушыларын шығару үшін `--loadbalancer <БАЛАНСИРОВЩИК_ID>` аргументін қосыңыз.

1. Тыңдаушы туралы ақпаратты алыңыз:

   ```console
   openstack loadbalancer listener show <ТЫҢДАУШЫ_ID>
   ```

   Команда шығарылымында:

   - `protocol` және `protocol_port` — тыңдаушы қосылымдарды қабылдайтын протокол мен порт.
   - `default_pool_id` — әдепкі пулдың идентификаторы.
   - `operating_status` — тыңдаушының [жұмыс күйінің статусы](../../concepts/lb-statuses#balancing-lb-statuses-operating).
   - `timeout_client_data` — клиенттің әрекетсіздік тайм-ауты, миллисекундпен.
   - `timeout_member_connect` — балансировщиктің бэкендпен қосылым орнату тайм-ауты, миллисекундпен.
   - `timeout_member_data` — бэкендтің әрекетсіздік тайм-ауты, миллисекундпен.
   - `timeout_tcp_inspect` — мазмұнды тексеру үшін қосымша TCP-пакеттерді күту уақыты, миллисекундпен.

</tabpanel>
</tabs>

## Тыңдаушы жасау {params[number=1.2;position=prefix;anchor=balancing-manage-listeners-add]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Тыңдаушы жасалатын балансировщиктің идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer list
   ```

1. (Міндетті емес) Әдепкі бойынша пайдаланылатын пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Тыңдаушы жасаңыз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer listener create \
       --name <ТЫҢДАУШЫ_АТАУЫ> \
       --protocol <ПРОТОКОЛ> \
       --protocol-port <ПОРТ_НӨМІРІ> \
       --default-pool <ПУЛ_ID> \
       --default-tls-container-ref <СЕРТИФИКАТ> \
       --allowed-cidr <CIDR> \
       --timeout-member-data <ТАЙМ-АУТ_1> \
       --timeout-member-connect <ТАЙМ-АУТ_2> \
       --timeout-client-data <ТАЙМ-АУТ_3> \
       --timeout-tcp-inspect <ТАЙМ-АУТ_4> \
       <БАЛАНСИРОВЩИК_ID>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer listener create `
       --name <ТЫҢДАУШЫ_АТАУЫ> `
       --protocol <ПРОТОКОЛ> `
       --protocol-port <ПОРТ_НӨМІРІ> `
       --default-pool <ПУЛ_ID> `
       --default-tls-container-ref <СЕРТИФИКАТ> `
       --allowed-cidr <CIDR> `
       --timeout-member-data <ТАЙМ-АУТ_1> `
       --timeout-member-connect <ТАЙМ-АУТ_2> `
       --timeout-client-data <ТАЙМ-АУТ_3> `
       --timeout-tcp-inspect <ТАЙМ-АУТ_4> `
       <БАЛАНСИРОВЩИК_ID>
   ```

   
   
   </tabpanel>
   </tabs>

   <info>

   
   `HTTP` және `TERMINATED_HTTPS` протоколдары үшін бэкендке `X-Forwarded-For` тақырыбын жіберуді қосуға болады. Ол үшін `--insert-headers X-Forwarded-For=true` аргументін қосыңыз.
   

   </info>

   Мұндағы:

   - `<ТЫҢДАУШЫ_АТАУЫ>` — тыңдаушының атауы.
   - `<ПРОТОКОЛ>` — балансировка протоколы. Мүмкін мәндер: `TCP`, `HTTP`, `HTTPS`, `TERMINATED_HTTPS`, `UDP`, `PROMETHEUS`. `PROMETHEUS` протоколы бар тыңдаушы [балансировщикті мониторингілеу](../../how-to-guides/lb-prometheus#balancing-lb-prometheus-listener) үшін пайдаланылады, оған пул тағайындалмайды.
   - `<ПОРТ_НӨМІРІ>` — тыңдаушы қосылымдарды қабылдайтын порт.
   - `<ПУЛ_ID>` — әдепкі пулдың идентификаторы. Аргументті көрсетпеуге және [пулды кейін тағайындауға](#balancing-manage-listeners-edit) болады.
   - `<СЕРТИФИКАТ>` — балансировщик SSL-қосылымды терминирлеу үшін пайдаланатын сертификатқа сілтеме. Аргумент тек `TERMINATED_HTTPS` протоколы үшін көрсетіледі, басқа протоколдар үшін оны командадан алып тастаңыз.
   - `<CIDR>` — қосылымдарға рұқсат етілген ішкі желілердің мекенжайлары. Бірнеше мән көрсету үшін `--allowed-cidr` аргументін қайталаңыз. Аргумент көрсетілмесе, қосылымдарға кез келген мекенжайдан рұқсат етіледі.
   - `<ТАЙМ-АУТ_1>` — сервердің әрекетсіздік тайм-ауты. Әдепкі бойынша — `50000`.
   - `<ТАЙМ-АУТ_2>` — балансировщиктің сервермен қосылым орнату тайм-ауты. Әдепкі бойынша — `5000`.
   - `<ТАЙМ-АУТ_3>` — клиенттің әрекетсіздік тайм-ауты. Әдепкі бойынша — `50000`.
   - `<ТАЙМ-АУТ_4>` — мазмұнды тексеру үшін қосымша TCP-пакеттерді күту. Әдепкі бойынша — `0`.
   - `<БАЛАНСИРОВЩИК_ID>` — тыңдаушы жасалатын балансировщиктің идентификаторы.

   Тайм-аут мәндері миллисекундпен беріледі.

</tabpanel>
</tabs>

## Тыңдаушыны өңдеу {params[number=1.3;position=prefix;anchor=balancing-manage-listeners-edit]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Тыңдаушының идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer listener list
   ```

1. Тыңдаушы параметрлерін өзгертіңіз. Тек өзгерту қажет аргументтерді көрсетіңіз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer listener set \
       --name <ТЫҢДАУШЫ_АТАУЫ> \
       --default-pool <ПУЛ_ID> \
       --default-tls-container-ref <СЕРТИФИКАТ> \
       --allowed-cidr <CIDR> \
       --timeout-member-data <ТАЙМ-АУТ_1> \
       --timeout-member-connect <ТАЙМ-АУТ_2> \
       --timeout-client-data <ТАЙМ-АУТ_3> \
       --timeout-tcp-inspect <ТАЙМ-АУТ_4> \
       <ТЫҢДАУШЫ_ID>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer listener set `
       --name <ТЫҢДАУШЫ_АТАУЫ> `
       --default-pool <ПУЛ_ID> `
       --default-tls-container-ref <СЕРТИФИКАТ> `
       --allowed-cidr <CIDR> `
       --timeout-member-data <ТАЙМ-АУТ_1> `
       --timeout-member-connect <ТАЙМ-АУТ_2> `
       --timeout-client-data <ТАЙМ-АУТ_3> `
       --timeout-tcp-inspect <ТАЙМ-АУТ_4> `
       <ТЫҢДАУШЫ_ID>
   ```

   
   
   </tabpanel>
   </tabs>

   Мұндағы:

   - `<ТЫҢДАУШЫ_АТАУЫ>` — тыңдаушының жаңа атауы.
   - `<ПУЛ_ID>` — әдепкі пулдың идентификаторы.
   - `<СЕРТИФИКАТ>` — балансировщик SSL-қосылымды терминирлеу үшін пайдаланатын сертификатқа сілтеме. Аргумент тек `TERMINATED_HTTPS` протоколы үшін көрсетіледі, басқа протоколдар үшін оны командадан алып тастаңыз.
   - `<CIDR>` — қосылымдарға рұқсат етілген ішкі желілердің мекенжайлары. Бірнеше мән көрсету үшін `--allowed-cidr` аргументін қайталаңыз. Мекенжайлардың ағымдағы тізімі жаңасымен ауыстырылады, сондықтан барлық қажетті ішкі желілерді тізімдеңіз.
   - `<ТАЙМ-АУТ_1>` — сервердің әрекетсіздік тайм-ауты, миллисекундпен. Әдепкі бойынша — `50000`.
   - `<ТАЙМ-АУТ_2>` — балансировщиктің сервермен қосылым орнату тайм-ауты, миллисекундпен. Әдепкі бойынша — `5000`.
   - `<ТАЙМ-АУТ_3>` — клиенттің әрекетсіздік тайм-ауты, миллисекундпен. Әдепкі бойынша — `50000`.
   - `<ТАЙМ-АУТ_4>` — мазмұнды тексеру үшін қосымша TCP-пакеттерді күту, миллисекундпен. Әдепкі бойынша — `0`.
   - `<ТЫҢДАУШЫ_ID>` — тыңдаушының идентификаторы.

   Тыңдаушының протоколы мен портын өзгертуге болмайды. Оларды өзгерту үшін тыңдаушыны жойып, қайта жасаңыз.

1. (Міндетті емес) Тыңдаушыдан әдепкі пулды ажырату үшін мына команданы орындаңыз:

   ```console
   openstack loadbalancer listener unset --default-pool <ТЫҢДАУШЫ_ID>
   ```

1. (Міндетті емес) Мекенжайлар бойынша шектеуді алып тастап, қосылымдарға кез келген мекенжайдан рұқсат ету үшін мына команданы орындаңыз:

   ```console
   openstack loadbalancer listener unset --allowed-cidrs <ТЫҢДАУШЫ_ID>
   ```

</tabpanel>
</tabs>

## Тыңдаушыны өшіру және қосу {params[number=1.4;position=prefix;anchor=balancing-manage-listeners-state]}

<warn>


Тыңдаушы өшірілгеннен кейін балансировщик оның портында қосылымдарды қабылдауды тоқтатады. Бұл сіздің сервисіңіздің қолжетімсіз болуына әкелмейтініне көз жеткізіңіз.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Тыңдаушының идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer listener list
   ```

1. Тыңдаушыны өшіріңіз:

   ```console
   openstack loadbalancer listener set --disable <ТЫҢДАУШЫ_ID>
   ```

   Тыңдаушы `OFFLINE` күйіне ауысады.

1. Тыңдаушыны қосу үшін мына команданы орындаңыз:

   ```console
   openstack loadbalancer listener set --enable <ТЫҢДАУШЫ_ID>
   ```

</tabpanel>
</tabs>

## Тыңдаушыны жою {params[number=1.5;position=prefix;anchor=balancing-manage-listeners-delete]}

<warn>


Тыңдаушы жойылғаннан кейін балансировщик оның портында қосылымдарды қабылдауды тоқтатады. Тыңдаушы әдепкі бойынша пайдаланған пул жойылмайды.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Тыңдаушының идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer listener list
   ```

1. Тыңдаушыны жойыңыз:

   ```console
   openstack loadbalancer listener delete <ТЫҢДАУШЫ_ID>
   ```

</tabpanel>
</tabs>
