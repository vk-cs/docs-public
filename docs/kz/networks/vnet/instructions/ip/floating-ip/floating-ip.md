# {heading(Floating IP-мекенжайлары)[id=vnet-floating-ip]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

Сіз Floating IP-адрестерін басқара аласыз: оларды қарау, жобаға қосу және жобадан шығару, сондай-ақ осы IP-адрестерін байланыстыру және ажырату.

## {heading(Floating IP-мекенжайларының тізімін қарау)[id=vnet-floating-ip-view]}

{tabs}

{tab(Жеке кабинет)}

1. {ifdef(public)}[Өтіңіз](https://kz.cloud.vk.kz/app/){/ifdef}{ifdef(private,private_pg,private_pdf,private_pg_pdf)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Өтіңіз]}{/ifdef} {var(cloud)} жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.

   Floating IP-адрестерінің тізімі көрсетіледі (**Сыртқы IP** бағаны).

{/tab}

{tab(OpenStack CLI)}

1. {ifdef(public)}OpenStack клиенті {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылғанына]} көз жеткізіңіз және жобада {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=аутентификациядан өтіңіз]}{/ifdef}{ifdef(private,private_pg,private_pdf,private_pg_pdf)}OpenStack CLI-ге қосылыңыз{/ifdef}.

1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip list
   ```

{/tab}

{/tabs}

## {heading(Floating IP-мекенжайын жобаға қосу)[id=vnet-floating-ip-add]}

{note:warn}
Floating IP-адрес ортақ пулдан кездейсоқ түрде тағайындалады.
{/note}

{tabs}

{tab(Жеке кабинет)}

1. {ifdef(public)}[Өтіңіз](https://kz.cloud.vk.kz/app/){/ifdef}{ifdef(private,private_pg,private_pdf,private_pg_pdf)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Өтіңіз]}{/ifdef} {var(cloud)} жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. **IP-ді жобаға қосу** батырмасын басыңыз.
1. (Опционалды) Сипаттама қосыңыз.
1. **IP қосу** батырмасын басыңыз.

{/tab}

{tab(OpenStack CLI)}

1. OpenStack клиенті {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылғанына]} көз жеткізіңіз және жобада {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=аутентификациядан өтіңіз]}.

1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip create ext-net
   ```

{/tab}

{/tabs}

## {heading(Floating IP-мекенжайының сипаттамасын өңдеу)[id=vnet-floating-ip-edit]}

{tabs}

{tab(Жеке кабинет)}

1. {ifdef(public)}[Өтіңіз](https://kz.cloud.vk.kz/app/){/ifdef}{ifdef(private,private_pg,private_pdf,private_pg_pdf)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Өтіңіз]}{/ifdef} {var(cloud)} жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. Қажетті Floating IP-адрес үшін ![ ](../../../../../assets/more-icon.svg "inline") белгішесін басып, **Сипаттаманы өңдеу** тармағын таңдаңыз.
1. Сипаттаманы орнатыңыз.
1. **Сақтау** батырмасын басыңыз.

{/tab}

{tab(OpenStack CLI)}

1. OpenStack клиенті {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылғанына]} көз жеткізіңіз және жобада {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=аутентификациядан өтіңіз]}.

1. Floating IP-адрестерінің {linkto(#vnet-floating-ip-view)[text=тізімін алыңыз]}. Тізімнен сипаттамасын өңдеу қажет болатын Floating IP-адрестің идентификаторын табыңыз.

1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip set <ID_FLOATING_IP-МЕКЕНЖАЙЫ> --description "<СИПАТТАМА>"
   ```

{/tab}

{/tabs}

{ifdef(public)}
## {heading(Биллингке арналған белгілерді орнату)[id=vnet-floating-ip-labels]}

{include(/kz/_includes/_billing-labels.md)[tags=description]}

{tabs}
{tab(Жеке кабинет)}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) {var(cloud)} жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. Қажетті Floating IP-адрес үшін ![ ](/kz/assets/more-icon.svg "inline") басып, **Биллинг белгілерін қосу** тармағын таңдаңыз.
1. Floating IP-адреске биллингке арналған белгіні мына тәсілдердің бірімен тағайындаңыз:

   {include(/kz/_includes/_billing-labels.md)[tags=steps]}

1. **Қосу** түймесін басыңыз.

   Қосылған белгі Floating IP-адрес жолындағы **Биллинг белгілері** бағанында көрсетіледі.

{/tab}
{/tabs}
{/ifdef}

## {heading(Floating IP-мекенжайын байланыстыру)[id=vnet-floating-ip-associate]}

{note:warn}
Floating IP-адресті тек Floating IP-адрес тиесілі сол {linkto(../../../concepts/net-types#vnet-net-types-external-net)[text=сыртқы желіге]} қолжетімділігі бар маршрутизаторға қосылған ішкі желідегі портқа ғана байланыстыруға болады.

Егер маршрутизатордың сыртқы желіге қолжетімділігі болмаса, Floating IP-адресті байланыстыру мүмкін болмайды.
{/note}

{tabs}

{tab(Жеке кабинет)}

1. {ifdef(public)}[Өтіңіз](https://kz.cloud.vk.kz/app/){/ifdef}{ifdef(private,private_pg,private_pdf,private_pg_pdf)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Өтіңіз]}{/ifdef} {var(cloud)} жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. **Ішкі IP** бағанында `Байланыстырылмаған` деп көрсетілген Floating IP-адрес үшін ![ ](../../../../../assets/more-icon.svg "inline") белгішесін басып, **IP байланыстыру** тармағын таңдаңыз.

   {note:info}Байланыстырылмаған IP-адрестерде көршілес бағанда байланыстыруға арналған сілтеме де бар. Floating IP-адресті басқа ішкі IP-адреске байланыстыру үшін, алдымен оны ағымдағы адресінен {linkto(#vnet-floating-ip-disassociate)[text=ажыратыңыз]}.{/note}

1. Ашылмалы тізімнен байланыстыру орындалатын ішкі IP-адресі бар OpenStack портын таңдаңыз.
1. **Растау** батырмасын басыңыз.

{/tab}

{tab(OpenStack CLI)}

1. OpenStack клиенті {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылғанына]} көз жеткізіңіз және жобада {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=аутентификациядан өтіңіз]}.

1. Floating IP-адрестерінің {linkto(#vnet-floating-ip-view)[text=тізімін алыңыз]}. Тізімнен портқа байланыстыру керек болатын Floating IP-адрестің идентификаторын табыңыз.
1. Порттар тізімін {linkto(../../ports#vnet-ports)[text=алыңыз]}. Тізімнен Floating IP-адресті байланыстыру керек болатын порттың идентификаторын табыңыз.
1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip set <ID_FLOATING_IP-МЕКЕНЖАЙЫ> --port <ПОРТ_ID>
   ```

{/tab}

{/tabs}

## {heading(Floating IP-мекенжайын байланыстырудан босу)[id=vnet-floating-ip-disassociate]}

{note:warn}
Бар Floating IP-мекенжайлары ешбір портқа тағайындалмаған жағдайда да тарифтенеді. Егер босатылған Floating IP-мекенжайы сізге енді қажет болмаса, оны {linkto(#vnet-floating-ip-delete)[text=өшіріңіз]}.
{/note}

{tabs}

{tab(Жеке кабинет)}

1. {ifdef(public)}[Өтіңіз](https://kz.cloud.vk.kz/app/){/ifdef}{ifndef(public)}{linkto(../../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Өтіңіз]}{/ifndef} {var(cloud)} жеке кабинетіне.
1. Қажетті IP-мекенжай орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → {ifndef(public)}**Жылжымалы IP**.{/ifndef}{ifdef(public)}**IP-мекенжайлар** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.{/ifdef}
1. Ішкі IP-мекенжайға байланыстырылған Floating IP-мекенжайы үшін ![ ](../../../../../assets/more-icon.svg "inline") түймесін басып, **IP-ді босату** тармағын таңдаңыз.
1. **Растау** түймесін басыңыз.

{/tab}

{tab(OpenStack CLI)}

1. OpenStack клиенті {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылғанын]} тексеріп, жобада {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=аутентификациядан өтіңіз]}.
1. Floating IP-мекенжайларының тізімін {linkto(#vnet-floating-ip-view)[text=алыңыз]}. Тізімнен порттан босату қажет Floating IP-мекенжайының идентификаторын табыңыз.
1. Команданы орындаңыз:

   ```console
   openstack floating ip unset <ID_FLOATING_IP-МЕКЕНЖАЙЫ> --port
   ```

{/tab}

{/tabs}

## {heading(Floating IP-мекенжайын жобадан шығару)[id=vnet-floating-ip-delete]}

{tabs}

{tab(Жеке кабинет)}

1. {ifdef(public)}[Өтіңіз](https://kz.cloud.vk.kz/app/){/ifdef}{ifdef(private,private_pg,private_pdf,private_pg_pdf)}{linkto(../../../../tools-for-using-services/account/instructions/lk-entry#tools-account-lk-entry)[text=Өтіңіз]}{/ifdef} {var(cloud)} жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. Қажетті Floating IP-адрес үшін ![ ](../../../../../assets/more-icon.svg "inline") белгішесін басып, **IP-ді жобадан шығару** тармағын таңдаңыз. Бірден бірнеше IP-адресті ажырату үшін, оларды құсбелгілер арқылы таңдап, **IP-ді жобадан шығару** батырмасын басыңыз.
1. **Растау** батырмасын басыңыз.

{/tab}

{tab(OpenStack CLI)}

1. OpenStack клиенті {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=орнатылғанына]} көз жеткізіңіз және жобада {linkto(../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=аутентификациядан өтіңіз]}.

1. Floating IP-адрестерінің {linkto(#vnet-floating-ip-view)[text=тізімін алыңыз]}. Тізімнен жобадан жою қажет болатын Floating IP-адрестің идентификаторын табыңыз.

1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip delete <ID_FLOATING_IP-МЕКЕНЖАЙЫ>
   ```

{/tab}

{/tabs}