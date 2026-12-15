# {heading(Тыңдаушыларды басқару)[id=balancing-manage-listeners]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

Балансировщиктің {linkto(../../concepts/about#balancing-load-balancer-objects)[text=тыңдаушыларын]} басқаруға болады: қарау, қосу, өңдеу, өшіру және жою.

## {heading(Тыңдаушы туралы ақпаратты қарау)[id=balancing-manage-listeners-list]}

{tabs}

{tab(OpenStack CLI)}

1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=қосымша пакетімен]} бірге {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылған]}.
   1. Сіз OpenStack CLI-де {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизациядан өте аласыз]}.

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
   - `operating_status` — тыңдаушының {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=жұмыс күйінің статусы]}.
   - `timeout_client_data` — клиенттің әрекетсіздік тайм-ауты, миллисекундпен.
   - `timeout_member_connect` — балансировщиктің бэкендпен қосылым орнату тайм-ауты, миллисекундпен.
   - `timeout_member_data` — бэкендтің әрекетсіздік тайм-ауты, миллисекундпен.
   - `timeout_tcp_inspect` — мазмұнды тексеру үшін қосымша TCP-пакеттерді күту уақыты, миллисекундпен.

{/tab}
{/tabs}

## {heading(Тыңдаушы жасау)[id=balancing-manage-listeners-add]}

{tabs}

{tab(OpenStack CLI)}

1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=қосымша пакетімен]} бірге {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылған]}.
   1. Сіз OpenStack CLI-де {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизациядан өте аласыз]}.

1. Тыңдаушы жасалатын балансировщиктің идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer list
   ```

1. (Міндетті емес) Әдепкі бойынша пайдаланылатын пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Тыңдаушы жасаңыз:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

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

   {/tab}
   {tab(Windows (PowerShell))}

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

   {/tab}
   {/tabs}

   {note:info}
   `HTTP` және `TERMINATED_HTTPS` протоколдары үшін бэкендке `X-Forwarded-For` тақырыбын жіберуді қосуға болады. Ол үшін `--insert-headers X-Forwarded-For=true` аргументін қосыңыз.
   {/note}

   Мұндағы:

   - `<ТЫҢДАУШЫ_АТАУЫ>` — тыңдаушының атауы.
   - `<ПРОТОКОЛ>` — балансировка протоколы. Мүмкін мәндер: `TCP`, `HTTP`, `HTTPS`, `TERMINATED_HTTPS`, `UDP`, `PROMETHEUS`. `PROMETHEUS` протоколы бар тыңдаушы {linkto(../../how-to-guides/lb-prometheus#balancing-lb-prometheus-listener)[text=балансировщикті мониторингілеу]} үшін пайдаланылады, оған пул тағайындалмайды.
   - `<ПОРТ_НӨМІРІ>` — тыңдаушы қосылымдарды қабылдайтын порт.
   - `<ПУЛ_ID>` — әдепкі пулдың идентификаторы. Аргументті көрсетпеуге және {linkto(#balancing-manage-listeners-edit)[text=пулды кейін тағайындауға]} болады.
   - `<СЕРТИФИКАТ>` — балансировщик SSL-қосылымды терминирлеу үшін пайдаланатын сертификатқа сілтеме. Аргумент тек `TERMINATED_HTTPS` протоколы үшін көрсетіледі, басқа протоколдар үшін оны командадан алып тастаңыз.
   - `<CIDR>` — қосылымдарға рұқсат етілген ішкі желілердің мекенжайлары. Бірнеше мән көрсету үшін `--allowed-cidr` аргументін қайталаңыз. Аргумент көрсетілмесе, қосылымдарға кез келген мекенжайдан рұқсат етіледі.
   - `<ТАЙМ-АУТ_1>` — сервердің әрекетсіздік тайм-ауты. Әдепкі бойынша — `50000`.
   - `<ТАЙМ-АУТ_2>` — балансировщиктің сервермен қосылым орнату тайм-ауты. Әдепкі бойынша — `5000`.
   - `<ТАЙМ-АУТ_3>` — клиенттің әрекетсіздік тайм-ауты. Әдепкі бойынша — `50000`.
   - `<ТАЙМ-АУТ_4>` — мазмұнды тексеру үшін қосымша TCP-пакеттерді күту. Әдепкі бойынша — `0`.
   - `<БАЛАНСИРОВЩИК_ID>` — тыңдаушы жасалатын балансировщиктің идентификаторы.

   Тайм-аут мәндері миллисекундпен беріледі.

{/tab}
{/tabs}

## {heading(Тыңдаушыны өңдеу)[id=balancing-manage-listeners-edit]}

{tabs}

{tab(OpenStack CLI)}

1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=қосымша пакетімен]} бірге {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылған]}.
   1. Сіз OpenStack CLI-де {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизациядан өте аласыз]}.

1. Тыңдаушының идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer listener list
   ```

1. Тыңдаушы параметрлерін өзгертіңіз. Тек өзгерту қажет аргументтерді көрсетіңіз:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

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

   {/tab}
   {tab(Windows (PowerShell))}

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

   {/tab}
   {/tabs}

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

{/tab}
{/tabs}

## {heading(Тыңдаушыны өшіру және қосу)[id=balancing-manage-listeners-state]}

{note:warn}
Тыңдаушы өшірілгеннен кейін балансировщик оның портында қосылымдарды қабылдауды тоқтатады. Бұл сіздің сервисіңіздің қолжетімсіз болуына әкелмейтініне көз жеткізіңіз.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=қосымша пакетімен]} бірге {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылған]}.
   1. Сіз OpenStack CLI-де {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизациядан өте аласыз]}.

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

{/tab}
{/tabs}

## {heading(Тыңдаушыны жою)[id=balancing-manage-listeners-delete]}

{note:warn}
Тыңдаушы жойылғаннан кейін балансировщик оның портында қосылымдарды қабылдауды тоқтатады. Тыңдаушы әдепкі бойынша пайдаланған пул жойылмайды.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=қосымша пакетімен]} бірге {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылған]}.
   1. Сіз OpenStack CLI-де {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизациядан өте аласыз]}.

1. Тыңдаушының идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer listener list
   ```

1. Тыңдаушыны жойыңыз:

   ```console
   openstack loadbalancer listener delete <ТЫҢДАУШЫ_ID>
   ```

{/tab}
{/tabs}
