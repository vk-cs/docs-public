# Порттар {params[number=1;position=prefix;anchor=vnet-ports]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сіз OpenStack порттарын басқара аласыз: порттарды қарау, қосу, өңдеу және жою.

<warn>


- Төменде көрсетілген барлық операциялар сыртқы желіде қолжетімсіз.
- `SNAT` құрылғысының порттарын басқаруға болмайды.
  

</warn>

## Порттар тізімін және олар туралы ақпаратты қарау {params[number=1.1;position=prefix;anchor=vnet-ports-view]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. Қажетті желінің атауын, содан кейін қажетті ішкі желінің атауын басыңыз.
1. **Порттар** қойындысына өтіңіз.

   Порттар тізімі көрсетіледі.

1. Қажетті порттың атауын басыңыз.

   Ол туралы ақпарат көрсетіледі.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Барлық порттардың тізімін көру үшін пәрменді орындаңыз:

   ```console
   openstack port list
   ```

1. Ішкі желідегі барлық порттардың тізімін көру үшін:

    1. Ішкі желілердің идентификаторлары мен атауларын алу үшін пәрменді орындаңыз:

       ```console
       openstack subnet list
       ```

    1. Пәрменді орындаңыз:

       ```console
       openstack port list --fixed-ip subnet=<ИМЯ_ИЛИ_ID_ПОДСЕТИ>
       ```

1. Порт туралы толық ақпаратты көру үшін бұрын алынған порт идентификаторын немесе атауын қойып, пәрменді орындаңыз:

   ```console
   openstack port show <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

Қолдау көрсетілетін параметрлер туралы толық ақпаратты алу үшін келесі пәрмендердің бірін пайдаланыңыз:

```console
openstack port list --help
```

```console
openstack subnet list --help
```

```console
openstack port show --help
```

</tabpanel>
</tabs>

## Портты қосу {params[number=1.2;position=prefix;anchor=vnet-ports-add]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. Қажетті желінің атауын, содан кейін қажетті ішкі желінің атауын басыңыз.
1. **Порттар** қойындысына өтіңіз.
1. **Порт қосу** батырмасын басыңыз.
1. Порт параметрлерін орнатыңыз:

    - порт атауы,
    - (опционалды) порттың DNS атауы,
    - порттың IP мекенжайы.

1. **Портты жасау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Пәрменді орындаңыз:

   ```console
   openstack port create <ИМЯ_ПОРТА> --network <ИМЯ_ИЛИ_ID_СЕТИ> --mac-address <MAC-АДРЕС> --fixed-ip subnet=<ИМЯ_ИЛИ_ID_ПОДСЕТИ>,ip-address=<IP-АДРЕС_ПОРТА>
   ```

Қолдау көрсетілетін параметрлер туралы толық ақпаратты алу үшін пәрменді пайдаланыңыз:

```console
openstack port create --help
```

</tabpanel>
</tabs>

## Портты қосу немесе өшіру {params[number=1.3;position=prefix;anchor=vnet-ports-on-off]}

### Портты қосу {params[number=1.3.1;position=prefix;anchor=vnet-ports-on]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болса, жалаушалар арқылы бірнеше өшірілген портты бірден қоса аласыз.

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. Қажетті желінің атауын, содан кейін қажетті ішкі желінің атауын басыңыз.
1. **Порттар** қойындысына өтіңіз.
1. Портты тәсілдердің бірімен қосыңыз:

    - Жалаушалар арқылы:

        1. Жалауша арқылы қажетті портты таңдаңыз.
        1. **Портты қосу** батырмасын басыңыз.
        1. Операцияның орындалуын растаңыз.

    - Мәзір арқылы:

        1. Қажетті порт үшін ![ ](../../../../assets/more-icon.svg "inline") белгішесін басып, **Портты қосу** тармағын таңдаңыз.
        1. Операцияның орындалуын растаңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. [Қажетті порттың атауын немесе идентификаторын алыңыз](#vnet-ports-view).

1. Пәрменді орындаңыз:

   ```console
   openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --enable
   ```

Қолдау көрсетілетін параметрлер туралы толық ақпаратты алу үшін пәрменді пайдаланыңыз:

```console
openstack port set --help
```

</tabpanel>
</tabs>

### Портты өшіру {params[number=1.3.2;position=prefix;anchor=vnet-ports-off]}

Өшірілген порт ешқандай трафикті өткізбейді.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болса, жалаушалар арқылы бірнеше қосылған портты бірден өшіре аласыз.

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. Қажетті желінің атауын, содан кейін қажетті ішкі желінің атауын басыңыз.
1. **Порттар** қойындысына өтіңіз.
1. Портты тәсілдердің бірімен өшіріңіз:

    - Жалаушалар арқылы:

        1. Жалауша арқылы қажетті портты таңдаңыз.
        1. **Портты өшіру** батырмасын басыңыз.
        1. Операцияның орындалуын растаңыз.

    - Мәзір арқылы:

        1. Қажетті порт үшін ![ ](../../../../assets/more-icon.svg "inline") белгішесін басып, **Портты өшіру** тармағын таңдаңыз.
        1. Операцияның орындалуын растаңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. [Қажетті порттың атауын немесе идентификаторын алыңыз](#vnet-ports-view).

1. Пәрменді орындаңыз:

   ```console
   openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --disable
   ```

Қолдау көрсетілетін параметрлер туралы толық ақпаратты алу үшін пәрменді пайдаланыңыз:

```console
openstack port set --help
```

</tabpanel>
</tabs>

## Портты өңдеу {params[number=1.4;position=prefix;anchor=vnet-ports-edit]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. Қажетті желінің атауын, содан кейін — қажетті ішкі желінің атауын басыңыз.
1. **Порттар** қойындысына өтіңіз.
1. Қажетті порт үшін ![ ](../../../../assets/more-icon.svg "inline") белгішесін басып, **Өңдеу** тармағын таңдаңыз.
1. Порт параметрлерін орнатыңыз:

    - порт атауы,
    - порттың DNS атауы,
    - порттың IP мекенжайы.

1. **Өзгерістерді сақтау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. [Қажетті порттың атауын немесе идентификаторын алыңыз](#vnet-ports-view).

1. Порт параметрлерін өзгертіңіз:

    - Порт атауы:

      ```console
      openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --name <НОВОЕ_ИМЯ>
      ```

    - Порттың DNS атауы:

      ```console
      openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --dns-name <НОВОЕ_ДОМЕННОЕ_ИМЯ>
      ```

    - Порттың IP мекенжайы:

      ```console
      openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --no-fixed-ip --fixed-ip subnet=<ИМЯ_ИЛИ_ID_ПОДСЕТИ>,ip-address=<НОВЫЙ_IP-АДРЕС_ПОРТА>
      ```

Қолдау көрсетілетін параметрлер туралы толық ақпаратты алу үшін пәрменді пайдаланыңыз:

```console
openstack port set --help
```

</tabpanel>
</tabs>

## Порт үшін қауіпсіздік топтарын баптау {params[number=1.5;position=prefix;anchor=vnet-ports-sg-manage]}

### Топты портқа тағайындау {params[number=1.5.1;position=prefix;anchor=vnet-ports-sg-set]}


<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. OpenStack клиентінің [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Қажетті порттың [атауын немесе идентификаторын алыңыз](../../../../networks/vnet/instructions/ports#vnet-ports-view).
1. Қажетті қауіпсіздік тобының [атауын немесе идентификаторын алыңыз](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view).
1. Қауіпсіздік тобын портқа тағайындаңыз:

     ```console

     openstack port set --security-group <ИМЯ_ИЛИ_ID_ГРУППЫ> <ИМЯ_ИЛИ_ID_ПОРТА>

     ```

</tabpanel>
</tabs>


### Топты порттан ажырату {params[number=1.5.2;position=prefix;anchor=vnet-ports-sg-unset]}


<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. OpenStack клиентінің [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Қажетті порттың [атауын немесе идентификаторын алыңыз](../../../../networks/vnet/instructions/ports#vnet-ports-view).
1. Қажетті қауіпсіздік тобының [атауын немесе идентификаторын алыңыз](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view).
1. Порттан ажыратыңыз:

    <tabs>
    <tablist>
    <tab>Одну группу безопасности</tab>
    <tab>Все группы безопасности</tab>
    </tablist>
    <tabpanel>
    
    

    ```console

    openstack port unset --security-group <ИМЯ_ИЛИ_ID_ГРУППЫ> <ИМЯ_ИЛИ_ID_ПОРТА>

    ```

    
    
    </tabpanel>
    <tabpanel>
    
    

    ```console

    openstack port set --no-security-group <ИМЯ_ИЛИ_ID_ПОРТА>

    ```

    
    
    </tabpanel>
    </tabs>

</tabpanel>
</tabs>



## Порт үшін IP Source Guard баптау {params[number=1.6;position=prefix;anchor=vnet-ports-ip-source-guard-manage]}

Бұл механизм бастапқы IP мекенжайы `allowed-address` тізімінде қамтылған трафиктің ғана порттан шығуына рұқсат береді.

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. [Қажетті порттың атауын немесе идентификаторын алыңыз](#vnet-ports-view).

1. Бір бастапқы IP мекенжайын қосу үшін пәрменді орындаңыз:

   ```console
   openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --allowed-address ip-address=<IP-АДРЕС>
   ```

   Егер тағы бірнеше IP мекенжайын қосу қажет болса, осы пәрменді олардың әрқайсысы үшін қайталаңыз.

1. Бір бастапқы IP мекенжайын жою үшін пәрменді орындаңыз:

   ```console
   openstack port unset <ИМЯ_ИЛИ_ID_ПОРТА> --allowed-address ip-address=<IP-АДРЕС>,mac-address=<MAC_АДРЕС>
   ```

   Егер тағы бірнеше IP мекенжайын жою қажет болса, осы пәрменді олардың әрқайсысы үшін қайталаңыз.

Қолдау көрсетілетін параметрлер туралы толық ақпаратты алу үшін келесі пәрмендердің бірін пайдаланыңыз:

```console
openstack port set --help
```

```console
openstack port unset --help
```

</tabpanel>
</tabs>

## Портты жою {params[number=1.7;position=prefix;anchor=vnet-ports-delete]}

<info>


Егер портты маршрутизатор пайдаланып тұрса, оны жою мүмкін емес.

</info>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болса, жалаушалар арқылы бірнеше портты бірден жоя аласыз.

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. Қажетті желінің атауын, содан кейін қажетті ішкі желінің атауын басыңыз.
1. **Порттар** қойындысына өтіңіз.
1. Портты тәсілдердің бірімен жойыңыз:

    - Жалаушалар арқылы:

        1. Жалауша арқылы қажетті портты таңдаңыз.
        1. **Портты жою** батырмасын басыңыз.
        1. Операцияның орындалуын растаңыз.

    - Мәзір арқылы:

        1. Қажетті порт үшін ![ ](../../../../assets/more-icon.svg "inline") белгішесін басып, **Портты жою** тармағын таңдаңыз.
        1. Операцияның орындалуын растаңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. [Қажетті порттың атауын немесе идентификаторын алыңыз](#vnet-ports-view).

1. Пәрменді орындаңыз:

   ```console
   openstack port delete <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

Қолдау көрсетілетін параметрлер туралы толық ақпаратты алу үшін пәрменді пайдаланыңыз:

```console
openstack port delete --help
```

</tabpanel>
</tabs>
