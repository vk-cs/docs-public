# Теңгеру ережелерін басқару {params[number=1;position=prefix;anchor=balancing-manage-rules]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Таңдалған жүктеме теңгергішінің теңгеру ережелерін басқара аласыз: оларды қарап шығу, қосу, өңдеу және жою.

## Ережені қосу {params[number=1.1;position=prefix;anchor=balancing-manage-rules-add]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.
1. Теңгергіштің атауын басыңыз.
1. **Теңгеру ережелері** секциясында **Ережені қосу** батырмасын басыңыз.
1. Ереже параметрлерін орнатыңыз:

   - **Протоколдар мен порттар**:

      - Теңгергіш пайдаланатын теңгеру протоколы және порт.
      - Тағайындалу протоколы мен порты.

      `TCP` теңгеру протоколын таңдағанда, екі тағайындалу протоколы қолжетімді болады: `TCP` немесе `PROXY`. Proxy protocol балансировщиктің артында тұрған серверлер оны қолдаса, пайдаланылуы мүмкін.

   - **Теңгеру әдісі**:

      - `LEAST_CONNECTIONS`: ең аз қосылым орнатылған бэкендті пайдалану.
      - `ROUND_ROBIN`: барлық бэкендтерді ретімен кезекпен таңдау.
      - `SOURCE_IP`: трафикті өңдеу үшін бэкендті нақты клиенттің IP-мекенжайына бекіту.

   - **Рұқсат етілген CIDR**: теңгергішке қосылуға рұқсат етілген IP-мекенжайлар немесе ішкі желі мекенжайлары. Бұл параметр теңгергішке қолжетімділікті тек сенімді мекенжайлармен шектеу үшін пайдаланылуы мүмкін.

      Егер параметр берілмесе, кез келген IP-мекенжайдан қосылуға рұқсат етіледі (бұл CIDR `0.0.0.0/0` мәніне баламалы).

   - **Timeout параметрлері**:

      - `Client data`: клиент әрекетсіздігінің тайм-ауты.
      - `Member connect`: бэкендпен қосылым орнату тайм-ауты.
      - `Member data`: бэкенд әрекетсіздігінің тайм-ауты.
      - `TCP inspect`: контентті инспекциялау кезінде қосымша TCP-сегменттерді күту тайм-ауты.

      Тайм-аут мәндері миллисекундпен беріледі. Ең аз мәні — `0`, ең көп мәні — `2073600000` (576 сағат).

   - **X-Forwarded-For тақырыбын жіберу** (тек HTTP және TERMINATED_HTTPS теңгеру протоколдары үшін): бэкендке тиісті HTTP-тақырыбын жіберуді қосуға мүмкіндік беретін опция. Әдепкі бойынша опция өшірулі.

   - **Sticky sessions**: опция сервермен ұзақ сессияларды бүкіл сессия бойы деректерді сақтай отырып қамтамасыз етеді.

      Егер опция қосылса, сұраулар таңдалған теңгеру әдісі бойынша серверлер арасында бөлінеді, бірақ қосылғаннан кейін сессия таңдалған серверге бекітіледі. Осы сессияның барлық кейінгі сұраулары теңгеру әдісін есепке алмастан сол серверге жіберіледі. Пайдаланушы сессияны өзі аяқтамағанша немесе сервер қолжетімсіз болмайынша сессия тоқтамайды. Мұндай жағдайда сұраулар теңгеру ережелеріне сәйкес басқа серверге жіберіледі.

      **Түрі** өрісі сессияны анықтауды баптауға мүмкіндік береді:

      - **APP-cookie бойынша**: сессия қолданба кодында берілген cookie бойынша анықталады. Егер осы параметр таңдалса, **Cookie name** өрісінде сессия анықталатын cookie мәнін көрсетіңіз.
      - **HTTP-cookie бойынша**: сессия жүктеме теңгергіші сервермен қосылу кезінде жасайтын және сессияға бекітетін cookie бойынша анықталады.
      - **Source IP бойынша**: сессияны серверге байлау үшін клиенттің IP-мекенжайы пайдаланылады. Бұл түрді тек клиенттің IP-мекенжайы сессия барысында өзгермесе ғана пайдаланыңыз.

   - **Келесі инстанстарға қолдану**: жүктеме теңгергіші үшін бэкендтер ретінде әрекет ететін виртуалды машиналар инстанстарын таңдауға арналған құралдар. Инстансты тізімнен таңдау арқылы да, инстансқа тағайындалған тегті таңдау арқылы да қосуға болады.

      <info>

      

      Таңдалған виртуалды машиналар үшін қауіпсіздік топтары тағайындалу порты мен протоколына трафикке рұқсат беретіндей етіп бапталуы керек.

      

      </info>

   - **Сертификат** (тек TERMINATED_HTTPS протоколы үшін): SSL-қосылымдарын терминациялау үшін теңгергіш пайдаланатын сертификат.

      Жаңа SSL-сертификатын жүктеуге немесе бұрын жүктелгенін таңдауға болады.

      <tabs>
      <tablist>
      <tab>Жаңа сертификатты жүктеу</tab>
      <tab>Барлардан таңдау</tab>
      </tablist>
      <tabpanel>
      
      

      1. Ашылмалы тізімнен **Жаңа сертификатты жүктеу** таңдаңыз.
      1. Өрістерді толтырыңыз:

         * **Сертификат атауы**: атауды енгізіңіз. Мысал: `example-com-2024`.
         * **Сертификат немесе сертификаттар тізбегі**: сертификат файлын жүктеңіз.
         * **Жабық кілт**: жабық кілт файлын жүктеңіз.
         * **Құпиясөз**: егер жабық кілт шифрланған болса, оның құпиясөзі бар файлды жүктеңіз.

      
      
      </tabpanel>
      <tabpanel>
      
      

      Егер сертификат бұрын жүктелген болса, оны ашылмалы тізімнен таңдаңыз.

      
      
      </tabpanel>
      </tabs>

1. **Келесі қадам** батырмасын басыңыз.
1. Бэкендтердің қолжетімділігін тексеру параметрлерін (healthcheck) толтырыңыз:

   - **Тексеру түрі**: `TCP` немесе `HTTP`.
   - **Интервал**: секундпен берілетін тексеру аралығы.
   - **Әрекеттер саны**: бэкендті қолжетімсіз деп танымас бұрын тексеруді қанша рет орындау керек.
   - **Тайм-аут**: бэкенд тексеруге жауап бермейді деп есептелетін уақыттың секундпен берілген шегі.

   Келесі параметрлер тек `HTTP` тексеру түрі үшін қолжетімді:

   - **HTTP-әдісі**: қолжетімділікті тексеру үшін пайдаланылатын әдіс.
   - **Жауап күйі**: осы [HTTP-күй](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) алынған жағдайда қолжетімділік тексеруі сәтті деп есептеледі.
   - **Сұрау жолы**: қолжетімділікті тексеру үшін жүгіну қажет жол.

1. **Қосу** батырмасын басыңыз.

</tabpanel>
<tabpanel>



<info>



Мұнда командалардың тек негізгі аргументтері келтірілген. Командалар мен олардың аргументтері туралы толығырақ OpenStack CLI анықтамасынан оқыңыз:

```console
openstack loadbalancer --help
openstack loadbalancer <КОМАНДА> --help
```

</info>

1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге.
   1. OpenStack CLI ішінде [авторизациялана](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) аласыз.


1. Теңгеру ережесін жасау үшін:

   1. Ереже жасалатын теңгергіштің [идентификаторын алыңыз](../../../../networks/balancing/instructions/manage-lb#balancing-manage-lb-list).

   1. Трафик тұтынушылары орналастырылатын пулды жасаңыз:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer pool create \
        --loadbalancer <ID_БАЛАНСИРОВЩИКА> \       
        --name <ИМЯ_ПУЛА> \       
        --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> \       
        --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer pool create `
        --loadbalancer <ID_БАЛАНСИРОВЩИКА> `
        --name <ИМЯ_ПУЛА> `
        --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> `
        --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ>
      ```

      
      
      </tabpanel>
      </tabs>

      Жасалған пулдың идентификаторын (`id`) жазып алыңыз.

   1. Пулдың қатысушылары (members) болатын виртуалды машиналардың IP-мекенжайларын анықтаңыз. Сондай-ақ виртуалды машиналар орналасқан ішкі желінің [идентификаторын анықтаңыз](../../../../networks/vnet/instructions/net#vnet-net-view).

      Бұл виртуалды машиналар не теңгеру ережесі жасалатын теңгергіш орналасқан ішкі желіде орналасуы, не осы ішкі желіден қолжетімді болуы тиіс.

   1. Осындай әрбір виртуалды машина үшін жасалған пулдың қатысушысы болатын member-объектісін жасаңыз:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer member create <ID_ПУЛА> \       
        --name <ИМЯ_УЧАСТНИКА> \       
        --address <IP-АДРЕС_ВМ> \        
        --subnet-id <ID_ПОДСЕТИ> \       
        --protocol-port <НОМЕР_ПОРТА_НАЗНАЧЕНИЯ>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer member create <ID_ПУЛА> `
        --name <ИМЯ_УЧАСТНИКА> `
        --address <IP-АДРЕС_ВМ> `
        --subnet-id <ID_ПОДСЕТИ> `
        --protocol-port <НОМЕР_ПОРТА_НАЗНАЧЕНИЯ>
      ```

      
      
      </tabpanel>
      </tabs>

      <warn>

      
      Бір пул шегіндегі барлық member-объектілер бірдей портты пайдалануы керек.
      

      </warn>

   1. Пул үшін healthmonitor-объектісін жасаңыз. Ол пул қатысушыларының (members) күйі мен қолжетімділігін тексереді.

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer healthmonitor create <ID_ПУЛА>  \      
        --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> \        
        --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> \        
        --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> \        
        --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПОПЫТОК> \        
        --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПОПЫТОК> \        
        --type <ТИП_ПРОВЕРКИ>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer healthmonitor create <ID_ПУЛА> `
        --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> `
        --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> `
        --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> `
        --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПОПЫТОК>`
        --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПОПЫТОК> `
        --type <ТИП_ПРОВЕРКИ>
      ```

      
      
      </tabpanel>
      </tabs>

   1. Кіріс қосылымдарды өңдейтін тыңдаушыны жасаңыз:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

         ```console
         openstack loadbalancer listener create <ID_БАЛАНСИРОВЩИКА> \          
           --name <ИМЯ_ПРОСЛУШИВАТЕЛЯ> \          
           --protocol <ПРОТОКОЛ> \           
           --default-pool <ID_ПУЛА> \           
           --protocol-port <НОМЕР_ПОРТА> \           
           --timeout-member-data <ТАЙМ-АУТ_1> \           
           --timeout-member-connect <ТАЙМ-АУТ_2> \           
           --timeout-client-data <ТАЙМ-АУТ_3> \          
           --timeout-tcp-inspect <ТАЙМ-АУТ_4>
         ```

         Мұнда:

         - `<ID_БАЛАНСИРОВЩИКА>` — жүктеме теңгергішінің идентификаторы.
         - `<ИМЯ_ПРОСЛУШИВАТЕЛЯ>` — тыңдаушы атауы.
         - `<ПРОТОКОЛ>` — теңгеру протоколы. Мүмкін мәндер: `TCP`, `HTTP`, `HTTPS`.
         - `<ID_ПУЛА>` — пул идентификаторы.
         - `<НОМЕР_ПОРТА>` — теңгеру протоколының порты.
         - `<ТАЙМ-АУТ_1>` — сервер әрекетсіздігінің тайм-ауты. Әдепкі мәні — `50000`.
         - `<ТАЙМ-АУТ_2>` — теңгергіштің сервермен қосылым орнату тайм-ауты. Әдепкі мәні — `5000`.
         - `<ТАЙМ-АУТ_3>` — клиент әрекетсіздігінің тайм-ауты. Әдепкі мәні — `50000`.
         - `<ТАЙМ-АУТ_4>` — мазмұнды тексеру үшін қосымша TCP-пакеттерді күту. Әдепкі мәні — `0`.

      
      
      </tabpanel>
      <tabpanel>
      
      

         ```console
         openstack loadbalancer listener create <ID_БАЛАНСИРОВЩИКА> `
           --name <ИМЯ_ПРОСЛУШИВАТЕЛЯ> `
           --protocol <ПРОТОКОЛ> `
           --default-pool <ID_ПУЛА> `
           --protocol-port <НОМЕР_ПОРТА> `
           --timeout-member-data <ТАЙМ-АУТ_1> `
           --timeout-member-connect <ТАЙМ-АУТ_2> `
           --timeout-client-data <ТАЙМ-АУТ_3> `
           --timeout-tcp-inspect <ТАЙМ-АУТ_4>
         ```

         Мұнда:

         - `<ID_БАЛАНСИРОВЩИКА>` — жүктеме теңгергішінің идентификаторы.
         - `<ИМЯ_ПРОСЛУШИВАТЕЛЯ>` — тыңдаушы атауы.
         - `<ПРОТОКОЛ>` — теңгеру протоколы. Мүмкін мәндер: `TCP`, `HTTP`, `HTTPS`.
         - `<ID_ПУЛА>` — пул идентификаторы.
         - `<НОМЕР_ПОРТА>` — теңгеру протоколының порты.
         - `<ТАЙМ-АУТ_1>` — сервер әрекетсіздігінің тайм-ауты. Әдепкі мәні — `50000`.
         - `<ТАЙМ-АУТ_2>` — теңгергіштің сервермен қосылым орнату тайм-ауты. Әдепкі мәні — `5000`.
         - `<ТАЙМ-АУТ_3>` — клиент әрекетсіздігінің тайм-ауты. Әдепкі мәні — `50000`.
         - `<ТАЙМ-АУТ_4>` — мазмұнды тексеру үшін қосымша TCP-пакеттерді күту. Әдепкі мәні — `0`.

      
      
      </tabpanel>
      </tabs>

1. Ережеге кіретін объектілерге қажетті баптауларды қолдану (`set`) немесе баптауларды алып тастау (`unset`) үшін тиісті командаларды пайдаланыңыз (мысалы, `openstack loadbalancer pool set`).

</tabpanel>
</tabs>

## Ережені өңдеу {params[number=1.2;position=prefix;anchor=balancing-manage-rules-edit]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.
1. Теңгергіштің атауын басыңыз.
1. **Теңгеру ережелері** секциясында теңгеру ережесі бар жолдағы қарындаш белгішесін басыңыз.
1. Өзгерістер енгізіп, **Өңдеу** батырмасын басыңыз.

</tabpanel>
<tabpanel>



<info>


Мұнда командалардың тек негізгі аргументтері келтірілген. Командалар мен олардың аргументтері туралы толығырақ OpenStack CLI анықтамасынан оқыңыз:

```console
openstack loadbalancer --help
openstack loadbalancer <КОМАНДА> --help
```

</info>

1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге.
   1. OpenStack CLI ішінде [авторизациялана](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) аласыз.

1. Жүктеме теңгергішінің идентификаторын анықтаңыз. Ол үшін теңгергіштер тізімін шығарыңыз:

   ```console
   openstack loadbalancer list
   ```
1. Жүктеме теңгергіші туралы ақпаратты алыңыз:

   ```console
   openstack loadbalancer show <ИМЯ_ИЛИ_ID_БАЛАНСИРОВЩИКА>
   ```
   Теңгергішпен байланысты пулдар мен тыңдағыштардың идентификаторларын жазып алыңыз.
1. Кіріс қосылымдарын өңдейтін тыңдағыштың параметрлерін өзгертіңіз:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer listener set \
          --name <ИМЯ_ПРОСЛУШИВАТЕЛЯ> \
          --timeout-member-data <ТАЙМ-АУТ_1> \
          --timeout-member-connect <ТАЙМ-АУТ_2> \
          --timeout-client-data <ТАЙМ-АУТ_3> \
          --timeout-tcp-inspect <ТАЙМ-АУТ_4> \
          <ИМЯ_ИЛИ_ID_ПРОСЛУШИВАТЕЛЯ>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer listener set `
          --name <ИМЯ_ПРОСЛУШИВАТЕЛЯ> `
          --timeout-member-data <ТАЙМ-АУТ_1> `
          --timeout-member-connect <ТАЙМ-АУТ_2> `
          --timeout-client-data <ТАЙМ-АУТ_3> `
          --timeout-tcp-inspect <ТАЙМ-АУТ_4> `
          <ИМЯ_ИЛИ_ID_ПРОСЛУШИВАТЕЛЯ>
      ```

      
      
      </tabpanel>
      </tabs>

      Мұнда:

      - `<ИМЯ_ПРОСЛУШИВАТЕЛЯ>` — тыңдағыштың атауы.
      - `<ТАЙМ-АУТ_1>` — сервердің әрекетсіздік тайм-ауты. Әдепкі бойынша — `50000`.
      - `<ТАЙМ-АУТ_2>` — теңгергіштің сервермен қосылым орнату тайм-ауты. Әдепкі бойынша — `5000`.
      - `<ТАЙМ-АУТ_3>` — клиенттің әрекетсіздік тайм-ауты. Әдепкі бойынша — `50000`.
      - `<ТАЙМ-АУТ_4>` — мазмұнды тексеру үшін қосымша TCP-пакеттерін күту. Әдепкі бойынша — `0`.
      - `<ИМЯ_ИЛИ_ID_ПРОСЛУШИВАТЕЛЯ>` — тыңдағыштың атауы немесе идентификаторы.

1. Теңгерімдеу пулы туралы ақпаратты алыңыз:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```
   Пул қатысушыларының қолжетімділігін тексеретін объектінің идентификаторын (`healthmonitor_id`) жазып алыңыз.
1. Трафик тұтынушылары орналастырылатын пулдың параметрлерін өзгертіңіз:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer pool set \
          --loadbalancer <ID_БАЛАНСИРОВЩИКА> \
          --name <ИМЯ_ПУЛА> \
          --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> \
          --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ> \
          <ID_ПУЛА>

      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer pool set `
          --loadbalancer <ID_БАЛАНСИРОВЩИКА> `
          --name <ИМЯ_ПУЛА> `
          --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> `
          --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ> `
          <ID_ПУЛА>
      ```

      
      
      </tabpanel>
      </tabs>
1. Пул қатысушыларының идентификаторларын алыңыз:

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```

1. Пул қатысушыларының параметрлерін өзгертіңіз:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer member set \
          --name <ИМЯ_УЧАСТНИКА> \
          --address <IP-АДРЕС_ВМ> \
          --subnet-id <ID_ПОДСЕТИ> \
          --protocol-port <НОМЕР_ПОРТА_НАЗНАЧЕНИЯ> \
          <ID_ПУЛА> \
          <ID_УЧАСТНИКА>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer member set `
          --name <ИМЯ_УЧАСТНИКА> `
          --address <IP-АДРЕС_ВМ> `
          --subnet-id <ID_ПОДСЕТИ> `
          --protocol-port <НОМЕР_ПОРТА_НАЗНАЧЕНИЯ> `
          <ID_ПУЛА> `
          <ID_УЧАСТНИКА>
      ```

      
      
      </tabpanel>
      </tabs>

      <warn>

      
      Бір пул шеңберіндегі барлық қатысушылар бірдей портты пайдалануы тиіс.
      

      </warn>

1. Қолжетімділікті тексеру параметрлерін өзгертіңіз:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer healthmonitor set \
          --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> \
          --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> \
          --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> \
          --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПОПЫТОК> \
          --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПОПЫТОК> \
          --type <ТИП_ПРОВЕРКИ> \
          <ID_HEALTHMONITOR-ОБЪЕКТА> 
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer healthmonitor set `
          --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> `
          --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> `
          --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> `
          --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПОПЫТОК>`
          --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПОПЫТОК> `
          --type <ТИП_ПРОВЕРКИ> `
          <ID_HEALTHMONITOR-ОБЪЕКТА> 
      ```

      
      
      </tabpanel>
      </tabs>

</tabpanel>
</tabs>

## Ережені жою {params[number=1.3;position=prefix;anchor=balancing-manage-rules-delete]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Жүктеме теңгергіштері** бөліміне өтіңіз.
1. Теңгергіштің атауын басыңыз.
1. **Теңгеру ережелері** секциясында теңгеру ережесі бар жолдағы себет белгішесін басып, жоюды растаңыз.

</tabpanel>
<tabpanel>



<info>


Мұнда командалардың тек негізгі аргументтері келтірілген. Командалар мен олардың аргументтері туралы толығырақ OpenStack CLI анықтамасынан оқыңыз:

```console
openstack loadbalancer --help
openstack loadbalancer <КОМАНДА> --help
```

</info>

1. Мыналарға көз жеткізіңіз:

   1. OpenStack CLI `python-octaviaclient` [орнатылған](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) [қосымша пакетімен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) бірге.
   1. OpenStack CLI ішінде [авторизациялана](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) аласыз.

1. Жүктеме теңгергішінің идентификаторын анықтаңыз. Ол үшін теңгергіштер тізімін шығарыңыз:

      ```console
      openstack loadbalancer list
      ```

1. Тыңдаушының идентификаторын анықтаңыз. Ол үшін жүктеме теңгергішінің тыңдаушылары тізімін шығарыңыз:

      ```console
      openstack loadbalancer listener list --load-balancer <ID_БАЛАНСИРОВЩИКА>
      ```

1. Осы тыңдаушы пайдаланатын пул идентификаторын анықтаңыз:

   ```console
   openstack loadbalancer listener show <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

   Пул идентификаторы `default_pool_id` өрісінде болады.

1. Тыңдаушыны жойыңыз:

   ```console
   openstack loadbalancer listener delete <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

1. Пулды жойыңыз:

   ```console
   openstack loadbalancer pool delete <ID_ПУЛА>
   ```

</tabpanel>
</tabs>
