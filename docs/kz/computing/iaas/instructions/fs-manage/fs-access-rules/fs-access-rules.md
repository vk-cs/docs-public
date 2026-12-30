# Қол жеткізу ережелерін басқару {params[number=1;position=prefix;anchor=iaas-fs-access-rules]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Қол жеткізу ережесін қосу {params[number=1.1;position=prefix;anchor=iaas-fs-access-rules-adding]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті файлдық қойма орналасқан [жобаны](/kz/tools-for-using-services/account/concepts/projects) таңдаңыз.
1. **Бұлттық есептеулер** → **Файлдық қойма** бөліміне өтіңіз.
1. Қажетті файлдық қойманың атауын басыңыз.
1. **Қол жеткізу ережелері** қойындысына өтіңіз.
1. **Жаңа ереже қосу** түймесін басыңыз.
1. Бастапқы көздің IP-ін немесе ішкі желі мекенжайын және қол жеткізу режимін көрсетіңіз.
1. **Ереже қосу** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#1_ustanovite_klient_openstack) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](/kz/tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Manila клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#openstack-install-package) көз жеткізіңіз.
1. Қол жеткізу ережесін пәрмен арқылы қосыңыз:

   ```console
   openstack share access create <ХРАНИЛИЩЕ> ip <IP_СЕТИ> --access-level <РЕЖИМ_ДОСТУПА>
   ```

   Мұнда:

   - `<ХРАНИЛИЩЕ>` — файлдық қойманың атауы немесе идентификаторы.
   - `<IP_СЕТИ>` — CIDR форматындағы файлдық қойма желісінің мекенжайы.
   - `<РЕЖИМ_ДОСТУПА>` — `rw` (оқу және жазу) немесе `ro` (тек оқу) мәндерін қабылдайтын аргумент.

1. Қол жеткізу ережелерінің тізімін сұратып, ереженің сәтті жасалғанын тексеріңіз:

   ```console
   openstack share access list <ХРАНИЛИЩЕ>
   ```

   Мұнда `<ХРАНИЛИЩЕ>` — файлдық қойманың атауы немесе идентификаторы.

</tabpanel>
</tabs>

## Қол жеткізу ережесін жою {params[number=1.2;position=prefix;anchor=iaas-fs-access-rules-deleting]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті файлдық қойма орналасқан [жобаны](/kz/tools-for-using-services/account/concepts/projects) таңдаңыз.
1. **Бұлттық есептеулер** → **Файлдық қойма** бөліміне өтіңіз.
1. Қажетті файлдық қойманың атауын басыңыз.
1. **Қол жеткізу ережелері** қойындысына өтіңіз.
1. Қажетті ереже үшін ![ ](/kz/assets/more-icon.svg "inline") белгішесін басып, **Жою** тармағын таңдаңыз.
1. **Растау** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#1_ustanovite_klient_openstack) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](/kz/tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Manila клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#openstack-install-package) көз жеткізіңіз.
1. Қол жеткізу ережелерінің тізімін сұратып, қажетті ереженің идентификаторын алыңыз:

   ```console
   openstack share access list <ХРАНИЛИЩЕ>
   ```

   Мұнда `<ХРАНИЛИЩЕ>` — файлдық қойманың атауы немесе идентификаторы.

1. Қол жеткізу ережесін пәрмен арқылы жойыңыз:

   ```console
   openstack share access delete <ХРАНИЛИЩЕ> <ID_ПРАВИЛА>
   ```

   Мұнда:

   - `<ХРАНИЛИЩЕ>` — файлдық қойманың атауы немесе идентификаторы.
   - `<ID_ПРАВИЛА>` — жойылуы керек қол жеткізу ережесінің идентификаторы.

</tabpanel>
</tabs>