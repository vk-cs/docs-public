# Жетілдірілген маршрутизатор арқылы жария қолжетімділікті баптау {params[number=1;position=prefix;anchor=bare-metal-configure-public-access]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Bare Metal серверіне [сыртқы желінің IP](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) арқылы қолжетімділікті [жетілдірілген маршрутизаторлардың](../../../../networks/vnet/concepts/router#vnet-router-advanced) көмегімен баптауға болады.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=bare-metal-router-preparatory-steps]}

1. Егер сізде Bare Metal сервері болмаса, оны [тапсырыс беріңіз](../../../../computing/bare-metal/instructions/manage-service#bare-metal-manage-service-order).
1. Жетілдірілген маршрутизаторды [жасаңыз](../../../../networks/vnet/instructions/advanced-router/manage-advanced-routers#vnet-manage-advanced-routers-add).

## 1. Сервер желісі туралы ақпарат алыңыз {params[number=1.2;position=prefix;anchor=bare-metal-router-get-info]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **Бұлтты есептеулер** → **Bare Metal** бөліміне өтіңіз.
1. Bare Metal серверлер тізімінен қажетті сервердің атауын басыңыз.
1. **Желі** қойындысына өтіңіз.

   Bare Metal серверіңіздің желі параметрлерін сақтап қойыңыз, олар кейін қажет болады. Мысал ретінде келесі мәндер қолданылады:

   - Желі атауы: `my-net`;
   - Шлюз: `10.0.0.1`;
   - CIDR: `10.0.0.0/24`;
   - IP мекенжайы: `10.0.0.2`.

## 2. Жетілдірілген маршрутизаторды баптаңыз {params[number=1.3;position=prefix;anchor=bare-metal-router-settings]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **Виртуалды желілер** → **Маршрутизаторлар** бөліміне өтіңіз.
1. Қажетті маршрутизатордың атауын басыңыз.
1. **Интерфейстер** қойындысына өтіңіз.
1. Ішкі желі үшін интерфейс қосыңыз:

   1. **Интерфейс қосу** түймесін басыңыз.
   1. Интерфейс атауын енгізіңіз. Әрі қарай мысал ретінде `my-private-interface` атауы қолданылады.
   1. Bare Metal сервері қосылған `my-net` ішкі желісінен `10.0.0.0/24` ішкі желісін таңдаңыз.
   1. **Қосу** түймесін басыңыз.
   1. Қосылған интерфейстің ішкі IP мекенжайын жазып алыңыз.

      Мысал ретінде `10.0.0.3` ішкі IP мекенжайы қолданылады.

1. Сыртқы желі үшін интерфейс қосыңыз:

   1. **Интерфейс қосу** түймесін басыңыз.
   1. Интерфейс атауын енгізіңіз.
   1. `internet` [сыртқы желісінен](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net) кез келген ішкі желіні таңдаңыз.
   1. **Қосу** түймесін басыңыз.
   1. Қосылған интерфейстің сыртқы IP мекенжайын жазып алыңыз.

      Мысал ретінде `95.163.182.106` сыртқы IP мекенжайы қолданылады.

1. **DNAT** қойындысына өтіңіз.
1. DNAT ережелерін баптаңыз:

   1. **DNAT ережесін қосу** түймесін басыңыз.
   1. `my-dnat-rule` ережесінің атауын енгізіңіз.
   1. Ішкі желіге қосылған `my-private-interface` интерфейсін таңдаңыз.
   1. **Протокол** өрісінде `Барлық протоколдар мен порттар` тармағын таңдаңыз.
   1. **Трансляциядан кейінгі IP** ретінде Bare Metal серверінің `10.0.0.2` ішкі IP мекенжайын көрсетіңіз.
   1. **Қосу** түймесін басыңыз.

## 3. Құпиясөз арқылы қолжетімділікті баптаңыз {params[number=1.4;position=prefix;anchor=bare-metal-router-assets]}

Егер бұл әлі жасалмаса, құпиясөз арқылы қолжетімділікті баптаңыз:

1. Bare Metal серверіне ішкі IP мекенжайы арқылы SSH көмегімен [қосылыңыз](../../../../computing/bare-metal/connect/connect-nix#bare-metal-connect-nix).

   Бұл қадамды орындау үшін [виртуалды машина](../../../../computing/iaas/concepts/vm#iaas-concepts-vm) түріндегі аралық хостты [Floating IP мекенжайымен](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) жасау қажет болады.

1. Егер сіз `root` есептік жазбасын пайдалансаңыз, `sudo` тобымен жеке пайдаланушы жасаңыз:

   <tabs>
   <tablist>
   <tab>Ubuntu/Debian</tab>
   <tab>CentOS/RHEL/AlmaLinux</tab>
   </tablist>
   <tabpanel>
   
   

   ```shell
   sudo useradd -m <ИМЯ_ПОЛЬЗОВАТЕЛЯ>    sudo usermod -aG sudo <ИМЯ_ПОЛЬЗОВАТЕЛЯ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```shell
   sudo useradd -m <ИМЯ_ПОЛЬЗОВАТЕЛЯ>    sudo usermod -aG wheel <ИМЯ_ПОЛЬЗОВАТЕЛЯ>
   ```

   
   
   </tabpanel>
   </tabs>

1. Құпиясөз орнатыңыз:

   ```shell
   sudo passwd <ИМЯ_ПОЛЬЗОВАТЕЛЯ>
   ```

   Мұнда `<ИМЯ_ПОЛЬЗОВАТЕЛЯ>` — есептік жазбаңыздың атауы. Егер ОЖ VK Cloud образдарынан орнатылған болса, [әдепкі есептік жазба атауын](../../../../computing/iaas/concepts/oper-system#iaas-oper-system-default-account) пайдалануға болады.

   <info>

   

   Берілген құпиясөзді тек VNC консолі арқылы қолжетімділік үшін пайдалануға болады. SSH арқылы қосылу бұрынғыдай тек кілттер жұбы арқылы орындалады.

   

   </info>

1. SSH сессиясын аяқтаңыз:

   ```shell
   quit
   ```

## 4. ОЖ-де желіні баптаңыз {params[number=1.5;position=prefix;anchor=bare-metal-router-settings-os]}

1. Серверге VNC консолі арқылы [қосылыңыз](../../../../computing/bare-metal/connect/console#bare-metal-console).
1. Пайдаланушы атын енгізіп, ENTER пернесін басыңыз.
1. Құпиясөзді енгізіңіз.

   Құпиясөзді енгізген кезде енгізілетін таңбалар консольде көрсетілмейді.

1. Жетілдірілген маршрутизатормен жұмыс істеу үшін ОЖ-де желіні баптаңыз.

   1. Маршруттар конфигурациясын тексеріп, ОЖ-дегі интерфейс атауын біліңіз:

      ```shell
      sudo ip route | grep default
      ```

      Шығыс мысалы:

      ```shell
      default via 10.0.0.1 dev eth0 proto kernel
      ```

      Мұнда `eth0` — жаңа маршрут жасау үшін қажет интерфейс атауы.

   1. Ағымдағы `default` маршрутын жойыңыз:

      ```shell
      sudo ip route delete default
      ```

   1. Жетілдірілген маршрутизатор арқылы жаңа `default` маршрут қосыңыз:

      ```shell
      sudo ip route add default via <IP-АДРЕС_ВНУТРЕННЕГО_ИНТЕРФЕЙСА> dev <ИНТЕРФЕЙС>
      ```

      Мұнда:

      - `<IP-АДРЕС_ВНУТРЕННЕГО_ИНТЕРФЕЙСА>` — жетілдірілген маршрутизаторды баптау кезінде ішкі интерфейске тағайындалған мекенжай.
      - `<ИНТЕРФЕЙС>` — жүйедегі интерфейс атауы.

      Мысалы:

      ```shell
      sudo ip route add default via 10.0.0.3 dev eth0
      ```

   <info>

   

   Өзгертілген маршрут сервер қайта жүктелгенге дейін сақталады. Қайта жүктегеннен кейін желі баптауын қайта орындау қажет болады.

   Маршрут түсіп қалмауы үшін, бірінші қадамда алынған желі параметрлерін пайдаланып, ОЖ-дегі желі интерфейсінің конфигурациясын [баптаңыз](../../../../computing/iaas/how-to-guides/interface-settings-check#iaas-interface-settings-check). Шлюз ретінде ішкі интерфейске тағайындалған IP мекенжайын көрсетіңіз.

   

   </info>

1. Серверге сыртқы мекенжай бойынша SSH арқылы [қосылыңыз](../../../../computing/bare-metal/connect/connect-nix#bare-metal-connect-nix).

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.6;position=prefix;anchor=bare-metal-router-clean-up]}

Жасалған ресурстар тарифке сәйкес есептеледі және есептеу ресурстарын тұтынады. Егер олар сізге енді қажет болмаса:

- Кейінірек пайдалану үшін аралық хостты [тоқтатыңыз](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) немесе оны біржола [жойыңыз](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete).
- Bare Metal серверін жалға алудан [басы тартыңыз](../../../../computing/bare-metal/instructions/manage-service#bare-metal-manage-service-delete).
- Аралық хостқа тағайындалған [Floating IP мекенжайын жойыңыз](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-delete). Жобада бар Floating IP мекенжайлары қандай да бір сервиске байланыстырылмаса да тарифтеледі.
