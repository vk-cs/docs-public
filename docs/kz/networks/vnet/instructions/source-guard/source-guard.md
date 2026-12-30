# IP Source Guard {params[number=1;position=prefix;anchor=vnet-source-guard]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[IP Source Guard](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-source-guard) пайдалану рұқсат етілген `allowed-address` IP мекенжайларының тізімі арқылы IP мекенжайын алмастыру шабуылдарынан қорғайды. Порт арқылы тек тізімде көрсетілген IP мекенжайларынан келетін трафик қана өтеді.

IP Source Guard қолдану мысалдары [виртуалды IP мекенжайын](../../../../networks/vnet/how-to-guides/vip-keepalived#vnet-vip-keepalived) және [VPN-туннельді](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel) ұйымдастыру жөніндегі практикалық нұсқаулықтарда келтірілген.

## Рұқсат етілген мекенжайлар тізіміне IP мекенжайын қосу {params[number=1.1;position=prefix;anchor=vnet-source-guard-allowed-ip-add]}

<warn>


 Өзіне өзі сілтеме жасайтын [қауіпсіздік тобы](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) бар порттарда рұқсат етілген IP мекенжайларының тізімін абайлап қолданыңыз (мысалы: `default` тобы). Егер осындай қауіпсіздік тобы бар порт үшін рұқсат етілген IP мекенжайларының тізімін жасасаңыз, онда осы IP мекенжайларынан келетін трафикке дәл осы топ тағайындалған желінің барлық порттарында рұқсат беріледі.

<details>
<summary>Бұл қалай жұмыс істейді?</summary>


Мысалы, `network` желісінде `default` тобы тағайындалған `port-vm-1` порты жасалған делік. Осы порт үшін рұқсат етілген IP мекенжайлары тізіміне `192.168.0.3` қосылған.

Сонда егер `network` желісінде `port-vm-2` портын жасап, оған `default` тобын тағайындасаңыз, `port-vm-2` үшін рұқсат етілген мекенжайлар тізімі бос болса да, бұл порт `192.168.0.3` IP мекенжайынан келетін трафикті өткізеді.
</details>

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Қажетті порттың [атауын немесе идентификаторын алыңыз](../../../../networks/vnet/instructions/ports#vnet-ports-view).

1. Команданы орындаңыз:

   ```console
   openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --allowed-address ip-address=<IP-АДРЕС>
   ```

1. (Опционалды) Басқа IP мекенжайлары үшін команданы қайталаңыз.

   Егер виртуалды машина арқылы өтетін барлық трафиктің порттан шығуына рұқсат беру қажет болса, `0.0.0.0/0` IP мекенжайы мәнін пайдаланыңыз. Бұл опция желінің аралық тораптары, мысалы, маршруттауыш, файервол немесе VPN-шлюз үшін пайдалы. Опцияны абайлап қолданыңыз — ол желіні шабуылдарға осал етуі мүмкін.

</tabpanel>
</tabs>

## Рұқсат етілген мекенжайлар тізімінен IP мекенжайын жою {params[number=1.2;position=prefix;anchor=vnet-source-guard-allowed-ip-delete]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Қажетті порттың [атауын немесе идентификаторын алыңыз](../../../../networks/vnet/instructions/ports#vnet-ports-view).

1. Команданы орындаңыз:

   ```console
   openstack port unset <ИМЯ_ИЛИ_ID_ПОРТА> --allowed-address ip-address=<IP-АДРЕС>,mac-address=<MAC-АДРЕС>
   ```

</tabpanel>
</tabs>

## Порт үшін рұқсат етілген мекенжайлар тізімін тазалау {params[number=1.3;position=prefix;anchor=vnet-source-guard-port-no-allowed]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Қажетті порттың [атауын немесе идентификаторын алыңыз](../../../../networks/vnet/instructions/ports#vnet-ports-view).

1. Команданы орындаңыз:

   ```console
   openstack port set --no-allowed-address <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

</tabpanel>
</tabs>

## Қолдау көрсетілетін параметрлер туралы ақпарат алу {params[number=1.4;position=prefix;anchor=vnet-source-guard-port-set-help]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Порт параметрлерін қалай өзгертуге болатынын келесі команданы орындап біліңіз:

   ```console
   openstack port set --help
   ```

1. Порт параметрлерін қалай қалпына келтіруге болатынын келесі команданы орындап біліңіз:

   ```console
   openstack port unset --help
   ```

</tabpanel>
</tabs>
