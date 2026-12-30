# Жеке DNS {params[number=1;position=prefix;anchor=dns-private-dns]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


VK Cloud ішіндегі private DNS — VK Cloud жобалық желілерінде жұмыс істейтін DNS серверінің функционалдығы. Инстанстарға DNS атаулары арқылы жүгінуге мүмкіндік береді.

Сервис private zone және виртуалды машиналар порттарының атауларын баптауды қолдайды. DNS сервері желідегі DHCP порттарымен бірдей мекенжайлар бойынша жауап береді. Private DNS жұмыс істеуі үшін желіде DHCP сервері қосулы болуы керек.

<warn>



[SDN Sprut](/kz/networks/vnet/concepts/sdn#sprut) жүйесінде private DNS қосылған ішкі желілер үшін DNS-сұраулар санына шектеу бар — секундына 200 сұраудан (QPS) артық емес. Осы шектен асатын барлық сұраулар қабылданбайды.

</warn>

## Желі үшін аймақ атауын өңдеу {params[number=1.1;position=prefix;anchor=dns-private-dns-zone]}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. Жалпы тізімде оның атауын басып, желі карточкасын ашыңыз.
1. **Желіні баптау** қойындысына өтіңіз.
1. **Аймақ** өрісіне аймақ атауын енгізіңіз.
1. **Өзгерістерді сақтау** батырмасын басыңыз.

<warn>


Аймақ атауының ең үлкен ұзындығы — 253 таңба. `[a-z0-9-]+\.` түріндегі блоктардан тұрады. Блоктың ең үлкен ұзындығы — 63 таңба. Блок `-` таңбасымен басталмауы және аяқталмауы тиіс.

</warn>

## DNS атауын баптау {params[number=1.2;position=prefix;anchor=dns-private-dns-name]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



DNS атауын баптаудың бірнеше тәсілі бар:

ВМ арқылы:

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. [жаңа виртуалды машинаны құруды](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create). **Желі баптаулары** қадамында **DNS атауы** өрісінде атауды көрсетіңіз.

Порт баптаулары арқылы:

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Виртуалды желілер** → **Желілер** бөліміне өтіңіз.
1. Жалпы тізімде оның атауын басып, желі карточкасын ашыңыз.
1. Жалпы тізімде оның атауын басып, ішкі желі карточкасын ашыңыз.
1. **Порттар** қойындысына өтіңіз.
1. Қажетті порт үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Портты өңдеу** тармағын таңдаңыз.
1. **DNS атауы** өрісінде атауды көрсетіңіз.
1. **Өзгерістерді сақтау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#1_ustanovite_klient_openstack) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).

1. Команданы орындап, инстанс порттарының тізімін алыңыз:

   ```console
   openstack port list --server <ID_СЕРВЕРА>
   ```

1. Команданы орындаңыз:

   ```console
   openstack port set --dns-name <DNS-ИМЯ> <ID_ПОРТА>
   ```

</tabpanel>
</tabs>

<warn>



Атаудың ең үлкен ұзындығы — 63 таңба. Тек цифрлар, кіші латын әріптері және `-` дефисі рұқсат етіледі.

</warn>

