# Балансировка пулдары мен бэкендтерді басқару {params[number=1;position=prefix;anchor=balancing-manage-pools]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Балансировка пулдарын, бэкендтерді және олардың қолжетімділігін тексеруді](../../concepts/about#balancing-load-balancer-objects) басқаруға болады: қарау, қосу, өңдеу, өшіру және жою.

## Пулдарды басқару {params[number=1.1;position=prefix;anchor=balancing-manage-balancer-pools]}

### Пул туралы ақпаратты қарау {params[number=1.1.1;position=prefix;anchor=balancing-manage-pools-list]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдар тізімін шығарыңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пул туралы ақпаратты алыңыз:

   ```console
   openstack loadbalancer pool show <ПУЛ_ID>
   ```

   Команда шығарылымында:

   - `operating_status` — пулдың [жұмыс күйінің статусы](../../concepts/lb-statuses#balancing-lb-statuses-operating).
   - `healthmonitor_id` — бэкендтердің қолжетімділігін тексеретін объектінің идентификаторы.
   - `members` — пул бэкендтерінің идентификаторлары.

</tabpanel>
</tabs>

### Пул жасау {params[number=1.1.2;position=prefix;anchor=balancing-manage-pools-add]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пул жасалатын балансировщиктің идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer list
   ```

1. Пул жасалатын тыңдаушының идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer listener list
   ```

1. Пул жасаңыз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer pool create \
       --name <ПУЛ_АТАУЫ> \
       --loadbalancer <БАЛАНСИРОВЩИК_ID> \
       --listener <ТЫҢДАУШЫ_ID> \
       --protocol <МАҚСАТТЫ_ПРОТОКОЛ> \
       --session-persistence=<СЕССИЯНЫ_САҚТАУ> \
       --lb-algorithm <БАЛАНСИРОВКА_АЛГОРИТМІ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer pool create `
       --name <ПУЛ_АТАУЫ> `
       --listener <ТЫҢДАУШЫ_ID> `
       --loadbalancer <БАЛАНСИРОВЩИК_ID> `
       --protocol <МАҚСАТТЫ_ПРОТОКОЛ> `
       --session-persistence=<СЕССИЯНЫ_САҚТАУ> `
       --lb-algorithm <БАЛАНСИРОВКА_АЛГОРИТМІ>
   ```

   
   
   </tabpanel>
   </tabs>

   Мұндағы:

   - `<ПУЛ_АТАУЫ>` — пулдың атауы.
   - `<ТЫҢДАУШЫ_ID>` — пул әдепкі пул болатын тыңдаушының идентификаторы.
   - `<БАЛАНСИРОВЩИК_ID>` — пул жасалатын балансировщиктің идентификаторы.
   - `<МАҚСАТТЫ_ПРОТОКОЛ>` — балансировщик бэкендтерге жүгінетін протокол. Мүмкін мәндер: `HTTP`, `HTTPS`, `TCP`, `PROXY`, `UDP`. Мақсатты протокол тыңдаушы үшін берілген балансировка протоколымен үйлесімді болуы керек.
   - `<СЕССИЯНЫ_САҚТАУ>` — сессияны сақтауды (sticky sessions) қосады. `кілт=мән` форматында беріледі, мысалы: `type=APP_COOKIE,cookie_name=PHPSESSIONID`.
   - `<БАЛАНСИРОВКА_АЛГОРИТМІ>` — [балансировка әдісі](../../concepts/about#balancing-load-balancer-methods). Мүмкін мәндер: `ROUND_ROBIN`, `LEAST_CONNECTIONS`, `SOURCE_IP`.

</tabpanel>
</tabs>

### Пулды өңдеу {params[number=1.1.3;position=prefix;anchor=balancing-manage-pools-edit]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пул параметрлерін өзгертіңіз. Тек өзгерту қажет аргументтерді көрсетіңіз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer pool set \
       --name <ПУЛ_АТАУЫ> \
       --session-persistence=<СЕССИЯНЫ_САҚТАУ> \
       --lb-algorithm <БАЛАНСИРОВКА_АЛГОРИТМІ> \
       <ПУЛ_ID>
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer pool set `
       --name <ПУЛ_АТАУЫ> `
       --session-persistence=<СЕССИЯНЫ_САҚТАУ> `
       --lb-algorithm <БАЛАНСИРОВКА_АЛГОРИТМІ> `
       <ПУЛ_ID>
   ```
   
   
   </tabpanel>
   </tabs>

   Мұндағы:

   - `<ПУЛ_АТАУЫ>` — пулдың жаңа атауы.
   - `<СЕССИЯНЫ_САҚТАУ>` — `кілт=мән` форматындағы сессияны сақтау (sticky sessions) баптаулары, мысалы: `type=APP_COOKIE,cookie_name=PHPSESSIONID`.
   - `<БАЛАНСИРОВКА_АЛГОРИТМІ>` — [балансировка әдісі](../../concepts/about#balancing-load-balancer-methods). Мүмкін мәндер: `ROUND_ROBIN`, `LEAST_CONNECTIONS`, `SOURCE_IP`.
   - `<ПУЛ_ID>` — пулдың идентификаторы.

1. (Міндетті емес) Сессияларды бекітуді өшіру үшін мына команданы орындаңыз:

   ```console
   openstack loadbalancer pool unset --session-persistence <ПУЛ_ID>
   ```

</tabpanel>
</tabs>

### Пулды өшіру және қосу {params[number=1.1.4;position=prefix;anchor=balancing-manage-pools-state]}

<warn>


Пул өшірілгеннен кейін оның бэкендтеріне трафик берілмейді. Бұл сіздің сервисіңіздің қолжетімсіз болуына әкелмейтініне көз жеткізіңіз.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пулды өшіріңіз:

   ```console
   openstack loadbalancer pool set --disable <ПУЛ_ID>
   ```

   Пул `OFFLINE` күйіне ауысады. Балансировщиктің [жұмыс күйінің статусы](../../concepts/lb-statuses#balancing-lb-statuses-operating) бұл ретте `ERROR` күйіне өзгермейді.

1. Пулды қосу үшін мына команданы орындаңыз:

   ```console
   openstack loadbalancer pool set --enable <ПУЛ_ID>
   ```

</tabpanel>
</tabs>

### Пулды жою {params[number=1.1.5;position=prefix;anchor=balancing-manage-pools-delete]}

<warn>


Пулды тыңдаушы әдепкі пул ретінде пайдаланып тұрғанда жою мүмкін емес. Пулмен бірге оның бэкендтері мен healthmonitor-объектісі жойылады.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пулды пайдаланатын [тыңдаушыны](../manage-listeners#balancing-manage-listeners) анықтаңыз. Ол үшін тыңдаушылар тізімін шығарып, `default_pool_id` өрісінде пулдың идентификаторы көрсетілгенін табыңыз:

   ```console
   openstack loadbalancer listener list
   openstack loadbalancer listener show <ТЫҢДАУШЫ_ID>
   ```

1. Тыңдаушыны жойыңыз:

   ```console
   openstack loadbalancer listener delete <ТЫҢДАУШЫ_ID>
   ```

1. Пулды жойыңыз:

   ```console
   openstack loadbalancer pool delete <ПУЛ_ID>
   ```

</tabpanel>
</tabs>

## Бэкендтерді басқару {params[number=1.2;position=prefix;anchor=balancing-manage-members]}

### Бэкендтерді қарау {params[number=1.2.1;position=prefix;anchor=balancing-manage-pools-members-list]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пул қатысушыларының (бэкендтердің) тізімін шығарыңыз:

   ```console
   openstack loadbalancer member list <ПУЛ_ID>
   ```

   Команда шығарылымында:

   - `id` — бэкендтің идентификаторы.
   - `address` және `protocol_port` — бэкендтің IP-мекенжайы мен порты.
   - `operating_status` — бэкендтің [жұмыс күйінің статусы](../../concepts/lb-statuses#balancing-lb-statuses-operating).
   - `weight` — бэкендтің салмақ коэффициенті.

1. Бэкенд туралы толық ақпарат алу үшін мына команданы орындаңыз:

   ```console
   openstack loadbalancer member show <ПУЛ_ID> <БЭКЕНД_ID>
   ```

</tabpanel>
</tabs>

### Бэкенд қосу {params[number=1.2.2;position=prefix;anchor=balancing-manage-pools-members-add]}

<warn>


Бір пулдағы барлық бэкендтер бірдей портты пайдалануы керек.

Виртуалды машинаның қауіпсіздік топтары мақсатты порт пен протоколға, сондай-ақ қолжетімділікті тексеру трафигіне рұқсат етуі керек.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пул қатысушысы болатын виртуалды машинаның IP-мекенжайын және ол орналасқан ішкі желінің [идентификаторын](../../../../networks/vnet/instructions/net#vnet-net-view) анықтаңыз. Виртуалды машина балансировщиктің ішкі желісінде орналасуы немесе одан қолжетімді болуы керек.
1. Бэкендті пулға қосыңыз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer member create \
       --name <БЭКЕНД_АТАУЫ> \
       --address <ВМ_IP-МЕКЕНЖАЙЫ> \
       --subnet-id <ІШКІ_ЖЕЛІ_ID> \
       --protocol-port <МАҚСАТТЫ_ПОРТ_НӨМІРІ> \
       --weight <САЛМАҚ> \
       <ПУЛ_ID>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer member create `
       --name <БЭКЕНД_АТАУЫ> `
       --address <ВМ_IP-МЕКЕНЖАЙЫ> `
       --subnet-id <ІШКІ_ЖЕЛІ_ID> `
       --protocol-port <МАҚСАТТЫ_ПОРТ_НӨМІРІ> `
       --weight <САЛМАҚ> `
       <ПУЛ_ID>
   ```

   
   
   </tabpanel>
   </tabs>

1. (Міндетті емес) Келесі бэкендті қосыңыз.

</tabpanel>
</tabs>

### Бэкендті өңдеу {params[number=1.2.3;position=prefix;anchor=balancing-manage-pools-members-edit]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пул қатысушысының (бэкендтің) идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer member list <ПУЛ_ID>
   ```

1. Бэкенд параметрлерін өзгертіңіз. Тек өзгерту қажет аргументтерді көрсетіңіз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer member set \
       --name <БЭКЕНД_АТАУЫ> \
       --weight <САЛМАҚ> \
       --monitor-port <ТЕКСЕРУ_ПОРТЫ> \
       --enable-backup \
       <ПУЛ_ID> <БЭКЕНД_ID>
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer member set `
       --name <БЭКЕНД_АТАУЫ> `
       --weight <САЛМАҚ> `
       --monitor-port <ТЕКСЕРУ_ПОРТЫ> `
       --enable-backup `
       <ПУЛ_ID> <БЭКЕНД_ID>
   ```
   
   
   </tabpanel>
   </tabs>

   Мұндағы:

   - `<БЭКЕНД_АТАУЫ>` — бэкендтің жаңа атауы.
   - `<САЛМАҚ>` — бэкендтің салмақ коэффициенті. Ол неғұрлым үлкен болса, бэкенд соғұрлым көп трафик алады.
   - `<ТЕКСЕРУ_ПОРТЫ>` — healthmonitor-объектісі бэкенд портынан өзгеше болған жағдайда тексерулерді жіберетін порт.
   - `--enable-backup` — бэкендті резервтік ету: ол тек барлық негізгі бэкендтер қолжетімсіз болғанда ғана трафик алады. Бэкендті негізгілер қатарына қайтару үшін аргументті `--disable-backup` аргументіне ауыстырыңыз.
   - `<ПУЛ_ID>` — пулдың идентификаторы.
   - `<БЭКЕНД_ID>` — бэкендтің идентификаторы.

   Бэкендтің IP-мекенжайы мен портын өзгертуге болмайды. Оларды өзгерту үшін бэкендті жойып, қайта қосыңыз.

</tabpanel>
</tabs>

### Бэкендті қызметтен шығару (DRAINING) {params[number=1.2.4;position=prefix;anchor=balancing-manage-pools-members-drain]}

`DRAINING` күйіндегі бэкенд жаңа қосылымдарды қабылдамайды, бірақ орнатылып қойған қосылымдарды аяқтайды.

<warn>


Егер пулдың барлық бэкендтерін `DRAINING` күйіне ауыстырсаңыз, балансировщиктің [жұмыс күйінің статусы](../../concepts/lb-statuses#balancing-lb-statuses-operating) `ERROR` күйіне өзгереді.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пул қатысушысының (бэкендтің) идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer member list <ПУЛ_ID>
   ```

1. Бэкенд үшін салмақ коэффициентін `0` етіп орнатыңыз:

   ```console
   openstack loadbalancer member set --weight 0 <ПУЛ_ID> <БЭКЕНД_ID>
   ```

   Бэкендтің жұмыс күйінің статусы `DRAINING` күйіне өзгереді.

Бэкендті қайтадан жұмысқа қосу үшін оған `0`-ден үлкен салмақ коэффициентін орнатыңыз. Мысал:

   ```console
   openstack loadbalancer member set --weight 10 <ПУЛ_ID> <БЭКЕНД_ID>
   ```

   Бэкендтің жұмыс күйінің статусы `ONLINE` күйіне өзгереді.

</tabpanel>
</tabs>

### Бэкендті өшіру және қосу {params[number=1.2.5;position=prefix;anchor=balancing-manage-pools-members-state]}

<warn>


Егер пулдың барлық бэкендтерін өшірсеңіз, балансировщиктің [жұмыс күйінің статусы](../../concepts/lb-statuses#balancing-lb-statuses-operating) `ERROR` күйіне өзгереді.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пул қатысушысының (бэкендтің) идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer member list <ПУЛ_ID>
   ```

1. Бэкендті өшіріңіз:

   ```console
   openstack loadbalancer member set --disable <ПУЛ_ID> <БЭКЕНД_ID>
   ```

   Бэкенд `OFFLINE` күйіне ауысады.

1. Бэкендті қосу үшін мына команданы орындаңыз:

   ```console
   openstack loadbalancer member set --enable <ПУЛ_ID> <БЭКЕНД_ID>
   ```

</tabpanel>
</tabs>

### Бэкендті жою {params[number=1.2.6;position=prefix;anchor=balancing-manage-pools-members-delete]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Пул қатысушысының (бэкендтің) идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer member list <ПУЛ_ID>
   ```

1. (Міндетті емес) Белсенді қосылымдарды үзбеу үшін [бэкендті DRAINING күйіне ауыстырыңыз](#balancing-manage-pools-members-drain) және олардың аяқталуын күтіңіз.
1. Бэкендті жойыңыз:

   ```console
   openstack loadbalancer member delete --wait <ПУЛ_ID> <БЭКЕНД_ID>
   ```

</tabpanel>
</tabs>

## Қолжетімділікті тексеруді басқару {params[number=1.3;position=prefix;anchor=balancing-manage-healthmonitor]}

### Қолжетімділікті тексеру қосу {params[number=1.3.1;position=prefix;anchor=balancing-manage-pools-healthmonitor-add]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Healthmonitor-объектісін жасаңыз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer healthmonitor create \
       --name <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_АТАУЫ> \
       --type <ТЕКСЕРУ_ТҮРІ> \
       --delay <КЕШІКТІРУ_СЕКУНДПЕН> \
       --timeout <ТАЙМ-АУТ_СЕКУНДПЕН> \
       --max-retries <СӘТТІ_ТЕКСЕРУЛЕР_САНЫ> \
       --max-retries-down <СӘТСІЗ_ТЕКСЕРУЛЕР_САНЫ> \
       <ПУЛ_ID>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer healthmonitor create `
       --name <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_АТАУЫ> `
       --type <ТЕКСЕРУ_ТҮРІ> `
       --delay <КЕШІКТІРУ_СЕКУНДПЕН> `
       --timeout <ТАЙМ-АУТ_СЕКУНДПЕН> `
       --max-retries <СӘТТІ_ТЕКСЕРУЛЕР_САНЫ> `
       --max-retries-down <СӘТСІЗ_ТЕКСЕРУЛЕР_САНЫ> `
       <ПУЛ_ID>
   ```

   
   
   </tabpanel>
   </tabs>

   Мұндағы:

   - `<HEALTHMONITOR-ОБЪЕКТІСІНІҢ_АТАУЫ>` — қолжетімділікті тексерудің атауы.
   - `<ТЕКСЕРУ_ТҮРІ>` — тексеру түрі. Мүмкін мәндер: `TCP`, `HTTP`.
   - `<КЕШІКТІРУ_СЕКУНДПЕН>` — тексерулер арасындағы интервал.
   - `<ТАЙМ-АУТ_СЕКУНДПЕН>` — тексеруге жауапты күту уақыты. Интервалдан аз болуы керек.
   - `<СӘТТІ_ТЕКСЕРУЛЕР_САНЫ>` — бэкенд `ONLINE` статусын алуы үшін қатарынан неше тексеру сәтті өтуі керек.
   - `<СӘТСІЗ_ТЕКСЕРУЛЕР_САНЫ>` — бэкенд `ERROR` статусын алғанға дейін қатарынан неше тексеру сәтсіз аяқталуы мүмкін.
   - `<ПУЛ_ID>` — балансировка пулының идентификаторы.

</tabpanel>
</tabs>

### Қолжетімділікті тексеру конфигурациясын қарау {params[number=1.3.2;position=prefix;anchor=balancing-manage-pools-healthmonitor-info]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Healthmonitor-объектісінің идентификаторын анықтаңыз. Ол `healthmonitor_id` өрісінде көрсетілген:

   ```console
   openstack loadbalancer pool show <ПУЛ_ID>
   ```

1. Тексеру конфигурациясы туралы толық ақпаратты алыңыз:

   ```console
   openstack loadbalancer healthmonitor show <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_ID>
   ```

</tabpanel>
</tabs>

### Қолжетімділікті тексеруді өңдеу {params[number=1.3.3;position=prefix;anchor=balancing-manage-pools-healthmonitor-edit]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Healthmonitor-объектісінің идентификаторын анықтаңыз. Ол `healthmonitor_id` өрісінде көрсетілген:

   ```console
   openstack loadbalancer pool show <ПУЛ_ID>
   ```

1. Тексеру параметрлерін өзгертіңіз. Тек өзгерту қажет аргументтерді көрсетіңіз:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer healthmonitor set \
       --name <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_АТАУЫ> \
       --delay <КЕШІКТІРУ_СЕКУНДПЕН> \
       --timeout <ТАЙМ-АУТ_СЕКУНДПЕН> \
       --max-retries <СӘТТІ_ТЕКСЕРУЛЕР_САНЫ> \
       --max-retries-down <СӘТСІЗ_ТЕКСЕРУЛЕР_САНЫ> \
       <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_ID>
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer healthmonitor set `
       --name <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_АТАУЫ> `
       --delay <КЕШІКТІРУ_СЕКУНДПЕН> `
       --timeout <ТАЙМ-АУТ_СЕКУНДПЕН> `
       --max-retries <СӘТТІ_ТЕКСЕРУЛЕР_САНЫ> `
       --max-retries-down <СӘТСІЗ_ТЕКСЕРУЛЕР_САНЫ> `
       <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_ID>
   ```
   
   
   </tabpanel>
   </tabs>

   Мұндағы:

   - `<HEALTHMONITOR-ОБЪЕКТІСІНІҢ_АТАУЫ>` — қолжетімділікті тексерудің жаңа атауы.
   - `<КЕШІКТІРУ_СЕКУНДПЕН>` — тексерулер арасындағы интервал.
   - `<ТАЙМ-АУТ_СЕКУНДПЕН>` — тексеруге жауапты күту уақыты. Интервалдан аз болуы керек.
   - `<СӘТТІ_ТЕКСЕРУЛЕР_САНЫ>` — бэкенд `ONLINE` статусын алуы үшін қатарынан неше тексеру сәтті өтуі керек.
   - `<СӘТСІЗ_ТЕКСЕРУЛЕР_САНЫ>` — бэкенд `ERROR` статусын алғанға дейін қатарынан неше тексеру сәтсіз аяқталуы мүмкін.
   - `<HEALTHMONITOR-ОБЪЕКТІСІНІҢ_ID>` — қолжетімділікті тексерудің идентификаторы.

</tabpanel>
</tabs>

### Қолжетімділікті тексеруді өшіру және қосу {params[number=1.3.4;position=prefix;anchor=balancing-manage-pools-healthmonitor-state]}

<warn>


Қолжетімділікті тексеру өшірулі тұрғанда бэкендтердің күйі бақыланбайды. Трафик қолжетімсіз бэкендтерге берілуі мүмкін.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Healthmonitor-объектісінің идентификаторын анықтаңыз. Ол `healthmonitor_id` өрісінде көрсетілген:

   ```console
   openstack loadbalancer pool show <ПУЛ_ID>
   ```

1. Тексеруді өшіріңіз:

   ```console
   openstack loadbalancer healthmonitor set --disable <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_ID>
   ```

1. Тексеруді қосу үшін мына команданы орындаңыз:

   ```console
   openstack loadbalancer healthmonitor set --enable <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_ID>
   ```

</tabpanel>
</tabs>

### Қолжетімділікті тексеруді жою {params[number=1.3.5;position=prefix;anchor=balancing-manage-pools-healthmonitor-delete]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install).
   1. Сіз OpenStack CLI-де [авторизациядан өте аласыз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пулдың идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer pool list
   ```

1. Healthmonitor-объектісінің идентификаторын анықтаңыз. Ол `healthmonitor_id` өрісінде көрсетілген:

   ```console
   openstack loadbalancer pool show <ПУЛ_ID>
   ```

1. Healthmonitor-объектісін жойыңыз:

   ```console
   openstack loadbalancer healthmonitor delete --wait <HEALTHMONITOR-ОБЪЕКТІСІНІҢ_ID>
   ```

   Жойылғаннан кейін пул бэкендтері `NO_MONITOR` статусын алады.

</tabpanel>
</tabs>
