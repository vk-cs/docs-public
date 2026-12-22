# Floating IP-мекенжайлары {params[number=1;position=prefix;anchor=vnet-floating-ip]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сіз Floating IP-адрестерін басқара аласыз: оларды қарау, жобаға қосу және жобадан шығару, сондай-ақ осы IP-адрестерін байланыстыру және ажырату.

## Floating IP-мекенжайларының тізімін қарау {params[number=1.1;position=prefix;anchor=vnet-floating-ip-view]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.

   Floating IP-адрестерінің тізімі көрсетіледі (**Сыртқы IP** бағаны).

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip list
   ```

</tabpanel>
</tabs>

## Floating IP-мекенжайын жобаға қосу {params[number=1.2;position=prefix;anchor=vnet-floating-ip-add]}

<warn>


Floating IP-адрес ортақ пулдан кездейсоқ түрде тағайындалады.

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. **IP-ді жобаға қосу** батырмасын басыңыз.
1. (Опционалды) Сипаттама қосыңыз.
1. **IP қосу** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip create ext-net
   ```

</tabpanel>
</tabs>

## Floating IP-мекенжайының сипаттамасын өңдеу {params[number=1.3;position=prefix;anchor=vnet-floating-ip-edit]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. Қажетті Floating IP-адрес үшін ![ ](../../../../../assets/more-icon.svg "inline") белгішесін басып, **Сипаттаманы өңдеу** тармағын таңдаңыз.
1. Сипаттаманы орнатыңыз.
1. **Сақтау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Floating IP-адрестерінің [тізімін алыңыз](#vnet-floating-ip-view). Тізімнен сипаттамасын өңдеу қажет болатын Floating IP-адрестің идентификаторын табыңыз.

1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip set <ID_FLOATING_IP-МЕКЕНЖАЙЫ> --description "<СИПАТТАМА>"
   ```

</tabpanel>
</tabs>

## Биллингке арналған белгілерді орнату {params[number=1.4;position=prefix;anchor=vnet-floating-ip-labels]}


[Биллингке арналған белгілер](/kz/intro/billing/concepts/balance#billing-details-labels) — VK Cloud ресурстары бойынша шығыстарды талдауға және оларды логикалық топтарға бөлуге көмектесетін кілт/мән жұптары. Кілт шығыстарды топтастыратын санатқа (мысалы, жоба немесе орта), ал мән осы санаттағы көрсеткішке жауап береді. Белгілер ресурстарды тұтыну туралы [гранулярлық есепте](/kz/intro/billing/concepts/balance#billing-details) көрсетіледі.

Белгілерді тек бұрыннан бар ресурстар үшін орнатуға болады. Ресурста бірнеше белгі болуы мүмкін.



<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. Қажетті Floating IP-адрес үшін ![ ](/kz/assets/more-icon.svg "inline") басып, **Биллинг белгілерін қосу** тармағын таңдаңыз.
1. Floating IP-адреске биллингке арналған белгіні мына тәсілдердің бірімен тағайындаңыз:

   
   
   - Жаңа белгі қосыңыз: белгінің кілті мен мәнін көрсетіп, ![ ](/kz/assets/plus-icon.svg "inline") белгішесін басыңыз.
   - Бар белгіні пайдаланыңыз: **Жасалған белгілерді көрсету** опциясын қосып, қажетті белгілерді таңдаңыз.
   
   

1. **Қосу** түймесін басыңыз.

   Қосылған белгі Floating IP-адрес жолындағы **Биллинг белгілері** бағанында көрсетіледі.

</tabpanel>
</tabs>

## Floating IP-мекенжайын байланыстыру {params[number=1.5;position=prefix;anchor=vnet-floating-ip-associate]}

<warn>


Floating IP-адресті тек Floating IP-адрес тиесілі сол [сыртқы желіге](../../../concepts/net-types#vnet-net-types-external-net) қолжетімділігі бар маршрутизаторға қосылған ішкі желідегі портқа ғана байланыстыруға болады.

Егер маршрутизатордың сыртқы желіге қолжетімділігі болмаса, Floating IP-адресті байланыстыру мүмкін болмайды.

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. **Ішкі IP** бағанында `Байланыстырылмаған` деп көрсетілген Floating IP-адрес үшін ![ ](../../../../../assets/more-icon.svg "inline") белгішесін басып, **IP байланыстыру** тармағын таңдаңыз.

   <info>

   Байланыстырылмаған IP-адрестерде көршілес бағанда байланыстыруға арналған сілтеме де бар. Floating IP-адресті басқа ішкі IP-адреске байланыстыру үшін, алдымен оны ағымдағы адресінен [ажыратыңыз](#vnet-floating-ip-disassociate).

   </info>

1. Ашылмалы тізімнен байланыстыру орындалатын ішкі IP-адресі бар OpenStack портын таңдаңыз.
1. **Растау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Floating IP-адрестерінің [тізімін алыңыз](#vnet-floating-ip-view). Тізімнен портқа байланыстыру керек болатын Floating IP-адрестің идентификаторын табыңыз.
1. Порттар тізімін [алыңыз](../../ports#vnet-ports). Тізімнен Floating IP-адресті байланыстыру керек болатын порттың идентификаторын табыңыз.
1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip set <ID_FLOATING_IP-МЕКЕНЖАЙЫ> --port <ПОРТ_ID>
   ```

</tabpanel>
</tabs>

## Floating IP-мекенжайын байланыстырудан босу {params[number=1.6;position=prefix;anchor=vnet-floating-ip-disassociate]}

<warn>


Бар Floating IP-мекенжайлары ешбір портқа тағайындалмаған жағдайда да тарифтенеді. Егер босатылған Floating IP-мекенжайы сізге енді қажет болмаса, оны [өшіріңіз](#vnet-floating-ip-delete).

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті IP-мекенжай орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-мекенжайлар** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. Ішкі IP-мекенжайға байланыстырылған Floating IP-мекенжайы үшін ![ ](../../../../../assets/more-icon.svg "inline") түймесін басып, **IP-ді босату** тармағын таңдаңыз.
1. **Растау** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанын](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) тексеріп, жобада [аутентификациядан өтіңіз](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Floating IP-мекенжайларының тізімін [алыңыз](#vnet-floating-ip-view). Тізімнен порттан босату қажет Floating IP-мекенжайының идентификаторын табыңыз.
1. Команданы орындаңыз:

   ```console
   openstack floating ip unset <ID_FLOATING_IP-МЕКЕНЖАЙЫ> --port
   ```

</tabpanel>
</tabs>

## Floating IP-мекенжайын жобадан шығару {params[number=1.7;position=prefix;anchor=vnet-floating-ip-delete]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті IP-адрес орналасқан жобаны таңдаңыз.
1. **Виртуалды желілер** → **IP-адрестер** бөліміне өтіңіз.
1. **Floating IP** қойындысына өтіңіз.
1. Қажетті Floating IP-адрес үшін ![ ](../../../../../assets/more-icon.svg "inline") белгішесін басып, **IP-ді жобадан шығару** тармағын таңдаңыз. Бірден бірнеше IP-адресті ажырату үшін, оларды құсбелгілер арқылы таңдап, **IP-ді жобадан шығару** батырмасын басыңыз.
1. **Растау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Floating IP-адрестерінің [тізімін алыңыз](#vnet-floating-ip-view). Тізімнен жобадан жою қажет болатын Floating IP-адрестің идентификаторын табыңыз.

1. Келесі пәрменді орындаңыз:

   ```console
   openstack floating ip delete <ID_FLOATING_IP-МЕКЕНЖАЙЫ>
   ```

</tabpanel>
</tabs>