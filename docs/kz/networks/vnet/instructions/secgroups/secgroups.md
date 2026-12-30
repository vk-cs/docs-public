# Қауіпсіздік топтары {params[number=1;position=prefix;anchor=vnet-secgroups]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Қауіпсіздік тобы — бұл инстанстар порттарына тағайындауға болатын трафиктің өтуіне арналған теңшелетін рұқсат ету ережелерінің жиынтығы.

## Қауіпсіздік топтарының тізімін және олар туралы ақпаратты қарау {params[number=1.1;position=prefix;anchor=vnet-secgroups-view]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Firewall баптаулары** бөліміне өтіңіз.

   Қауіпсіздік топтарының тізімі көрсетіледі.

1. Қауіпсіздік тобының атауын басыңыз.

   Ол туралы толық ақпараты бар бет ашылады.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Қауіпсіздік топтарының тізімін көру үшін келесі команданы орындаңыз:

   ```console
   openstack security group list
   ```

1. Қауіпсіздік тобы туралы толық ақпаратты көру үшін келесі команданы орындаңыз:

   ```console
   openstack security group show <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

1. Қауіпсіздік тобының ережелерін көру үшін:

   ```console
   openstack security group rule list --long <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

</tabpanel>
</tabs>

## Қауіпсіздік тобын жасау {params[number=1.2;position=prefix;anchor=vnet-secgroups-add]}

<warn>


Топ идентификаторы платформаның барлық сервистерінде көрсетіле бермейді. Кейін оларды оңай ажырату үшін топтарды бірегей атаулармен жасаңыз.

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Firewall баптаулары** бөліміне өтіңіз.
1. **Қосу** батырмасын басыңыз.
1. Қауіпсіздік тобының атауын енгізіңіз.
1. Сипаттаманы қосыңыз.
1. **Топты жасау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Жобадағы қауіпсіздік топтарын қарап шығыңыз:

   ```console
   openstack security group list
   ```

1. Қауіпсіздік тобы туралы ақпаратты алыңыз:

   ```console
   openstack security group show <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

1. Қауіпсіздік тобын жасаңыз:

   ```console
   openstack security group create --description <ОПИСАНИЕ_ГРУППЫ> <НАЗВАНИЕ_НОВОЙ_ГРУППЫ>
   ```

</tabpanel>
</tabs>

## Қауіпсіздік тобының атауын және сипаттамасын өңдеу {params[number=1.3;position=prefix;anchor=vnet-secgroups-edit]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Жобаны таңдаңыз.
1. **Виртуалды желілер** → **Firewall баптаулары** бөліміне өтіңіз.
1. Қауіпсіздік тобының атауын басыңыз.

   Оны туралы толық ақпарат бар бет ашылады.

1. Қауіпсіздік тобының атауының жанындағы қалам белгішесін басыңыз.

   Қауіпсіздік тобының атауын және (қажет болса) сипаттамасын өңдеңіз.

1. **Сақтау** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Қауіпсіздік тобының сипаттамасы мен атауын өзгерту үшін команда орындаңыз:

   ```console
   openstack security group set --description <ҚАУІПСІЗДІК_ТОБЫНЫҢ_СИПАТТАМАСЫ> --name <ҚАУІПСІЗДІК_ТОБЫНЫҢ_АТАУЫ> <ҚАУІПСІЗДІК_ТОБЫНЫҢ_ID>
   ```

</tabpanel>
</tabs>

## Ереже қосу {params[number=1.4;position=prefix;anchor=vnet-secgroups-add-rule]}

Қауіпсіздік тобының ережесі — бұл трафиктің өту шарттарын анықтайтын параметрлер жиынтығы. Ережелер қауіпсіздік топтарына қосылады, ал бұл топтар өз кезегінде инстанстар порттарына қолданылады.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Firewall баптаулары** бөліміне өтіңіз.
1. Қауіпсіздік тобының атауын басыңыз.
1. **Кіріс трафик** және **Шығыс трафик** блоктарында **+ Ереже қосу** түймесін басыңыз.
1. Трафик түрін таңдаңыз (SSH, HTTP, HTTPS және т.б.). Кейбір түрлерді таңдағанда, ереженің қалған параметрлері алдын ала бапталады немесе қолжетімсіз болады.
1. Қажетті протоколды көрсетіңіз.
1. Трафикке рұқсат берілетін портты көрсетіңіз.
1. **Қашықтағы мекенжай** бөлімінде таңдалған трафик түріне рұқсат берілетін мекенжайды көрсетіңіз:

   <tabs>
   <tablist>
   <tab>Барлық IP мекенжайлары</tab>
   <tab>IP мекенжайларының ауқымы</tab>
   <tab>Қауіпсіздік тобы</tab>
   </tablist>
   <tabpanel>
   
   

   Ереже барлық IP мекенжайлары үшін трафикке рұқсат береді.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Ереже тек көрсетілген IP мекенжайы үшін трафикке рұқсат береді:

    1. Пайда болған өріске түйіннің IP мекенжайын немесе `0.0.0.0/0` пішіміндегі маскасы бар ішкі желіні көрсетіңіз.

    1. (Опционалды) Құрылғыңыз үшін трафикке рұқсат беру үшін **Менің IP-мді пайдалану** батырмасын басыңыз.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Ереже көрсетілген қауіпсіздік тобы тағайындалған түйіндермен трафик алмасуға рұқсат береді.

   Пайда болған өрісте қауіпсіздік тобын таңдаңыз.

   
   
   </tabpanel>
   </tabs>

1. (Опционалды) **Сипаттама қосу** батырмасын басып, пайда болған өрісте жаңа ережені сипаттаңыз.
1. **Ережені сақтау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Топ ережелерінің тізімін қарап шығыңыз:

   ```console
   openstack security group rule list --long <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

1. Ереже жасаңыз:

   ```console
   openstack security group rule create <АРГУМЕНТЫ> <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

   Ережені жасау командасының қолжетімді аргументтері:

    - `--remote-ip` — қосылуға болатын мекенжайды көрсетеді (CIDR пішімінде).
    - `--remote-group` — инстанстары трафик көзі бола алатын топты көрсетеді.
    - `--dst-port` — тағайындалу порты, TCP және UDP протоколдары үшін қажет.
    - `--protocol` — протокол, атауын, нөмірін немесе барлық протоколдарға рұқсатты (any) көрсетуге болады.
    - `--description` — еркін сипаттама.
    - `--icmp-type` — ICMP түрі.
    - `--icmp-code` — ICMP коды.
    - `--ingress` — ережені кіріс трафикке қолдану.
    - `--egress` — ережені шығыс трафикке қолдану.
    - `--ethertype` — EtherType мәні (IPv4, IPv6).

</tabpanel>
</tabs>

## Ережені жою {params[number=1.5;position=prefix;anchor=vnet-secgroups-delete-rule]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Firewall баптаулары** бөліміне өтіңіз.
1. Қауіпсіздік тобының атауын басыңыз.
1. Қажетті ереже тағайындалған ВМ бар жолдағы қоқыс жәшігі белгішесін басыңыз.
1. **Растау** батырмасын басыңыз.
1. Жойылуы керек ереже үшін ![ ](../../../../assets/more-icon.svg "inline") батырмасын басып, **Жою** тармағын таңдаңыз.
1. **Растау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Ереже туралы толық ақпаратты көру үшін келесі команданы орындаңыз:

   ```console
   openstack security group rule show <ID_ПРАВИЛА>
   ```

1. Ережені жою үшін келесі команданы орындаңыз:

   ```console
   openstack security group rule delete <ID_ПРАВИЛА>
   ```

</tabpanel>
</tabs>

## Топты инстансқа тағайындау {params[number=1.6;position=prefix;anchor=vnet-secgroups-instance-add-sg]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Firewall баптаулары** бөліміне өтіңіз.
1. Қауіпсіздік тобының атауын басыңыз.
1. **Ережелер тобы бар виртуалды машиналар** бөлімінде **Виртуалды машинаны қосу** батырмасын басыңыз.
1. Топ қосылатын инстанстарды таңдаңыз.
1. **Ережелер тобын қосу** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Келесі команданы орындаңыз:

   ```console
   openstack server add security group <ID_ИНСТАНСА> <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

</tabpanel>
</tabs>

## Топты портқа тағайындау {params[number=1.7;position=prefix;anchor=vnet-secgroups-port-set-sg]}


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


## Топты инстанстан ажырату {params[number=1.8;position=prefix;anchor=vnet-secgroups-instance-remove-sg]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Firewall баптаулары** бөліміне өтіңіз.
1. Қауіпсіздік тобының атауын басыңыз.
1. **Ережелер тобы бар виртуалды машиналар** бөлімінде инстанс жолының үстіне меңзерді апарыңыз.
1. Қоқыс жәшігі белгішесін басыңыз.
1. **Растау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Келесі команданы орындаңыз:

   ```console
   openstack server remove security group <ID_ИНСТАНСА> <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

</tabpanel>
</tabs>

## Топты порттан ажырату {params[number=1.9;position=prefix;anchor=vnet-secgroups-port-unset-sg]}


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


## Қауіпсіздік тобын жою {params[number=1.10;position=prefix;anchor=vnet-secgroups-delete]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



<warn>


Топты осы топты пайдаланатын порттар бар болғанша жою мүмкін емес. Сондай-ақ `default` қауіпсіздік тобын және басқа да алдын ала бапталған топтарды жоюға болмайды.

</warn>

Бұл топтық операция: қажет болса, бірнеше қауіпсіздік тобын бірден жалаушалар арқылы таңдап, жоюға болады.

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Firewall баптаулары** бөліміне өтіңіз.
1. Жойылуы керек қауіпсіздік тобы үшін ![ ](../../../../assets/more-icon.svg "inline") батырмасын басып, **Жою** тармағын таңдаңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Келесі команданы орындаңыз:

   ```console
   openstack security group delete <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

</tabpanel>
</tabs>