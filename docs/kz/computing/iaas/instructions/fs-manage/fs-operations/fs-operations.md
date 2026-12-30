# Файлдық сақтау орындарын басқару {params[number=1;position=prefix;anchor=iaas-fs-operations]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Файлдық сақтау орындарының тізімін қарау {params[number=1.1;position=prefix;anchor=iaas-fs-operations-list-view]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті файлдық сақтау орны орналасқан [жобаны](/kz/tools-for-using-services/account/concepts/projects) таңдаңыз.
1. **Бұлтты есептеулер** → **Файлдық сақтау орны** бөліміне өтіңіз. Файлдық сақтау орындарының тізімі көрсетіледі.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#1_ustanovite_klient_openstack) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](/kz/tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Manila клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#openstack-install-package) көз жеткізіңіз.
1. Келесі команданы орындаңыз:

   ```console
   openstack share list
   ```

</tabpanel>
</tabs>

## Файлдық сақтау орны туралы ақпаратты қарау {params[number=1.2;position=prefix;anchor=iaas-fs-operations-info-view]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті файлдық сақтау орны орналасқан [жобаны](/kz/tools-for-using-services/account/concepts/projects) таңдаңыз.
1. **Бұлтты есептеулер** → **Файлдық сақтау орны** бөліміне өтіңіз.
1. Қажетті файлдық сақтау орнының атауын басыңыз. Ол туралы ақпарат көрсетіледі.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#1_ustanovite_klient_openstack) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](/kz/tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Manila клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#openstack-install-package) көз жеткізіңіз.
1. Келесі команданы орындаңыз:

   ```console
   openstack share show <ХРАНИЛИЩЕ>
   ```

   Мұнда `<ХРАНИЛИЩЕ>` — файлдық сақтау орнының атауы немесе идентификаторы.

</tabpanel>
</tabs>

## Файлдық сақтау орнының өлшемін ұлғайту {params[number=1.3;position=prefix;anchor=iaas-fs-operations-size]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті файлдық сақтау орны орналасқан [жобаны](/kz/tools-for-using-services/account/concepts/projects) таңдаңыз.
1. **Бұлтты есептеулер** → **Файлдық сақтау орны** бөліміне өтіңіз.
1. Қажетті сақтау орны үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Өлшемін өзгерту** тармағын таңдаңыз.
1. Мәнді енгізіп, **Растау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#1_ustanovite_klient_openstack) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](/kz/tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Manila клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#openstack-install-package) көз жеткізіңіз.
1. Келесі команданы орындаңыз:

   ```console
   openstack share extend <ХРАНИЛИЩЕ> <РАЗМЕР>
   ```

   Мұнда:

   - `<ХРАНИЛИЩЕ>` — файлдық сақтау орнының атауы немесе идентификаторы.
   - `<РАЗМЕР>` — файлдық сақтау орнының ГБ-тағы жаңа өлшемі.

</tabpanel>
</tabs>

<info>


Файлдық сақтау орнының өлшемін азайтуға болмайды.

</info>

## Файлдық сақтау орнын және оның желісін жою {params[number=1.4;position=prefix;anchor=iaas-fs-operations-delete]}

Файлдық сақтау орнын жою үшін алдымен оны виртуалды машиналарда [ажырату](/kz/computing/iaas/instructions/fs-manage/fs-connect#iaas-fs-connect-unmount) және оның барлық снимоктарын [жою](../fs-snapshots#iaas-fs-snapshots-deleting) қажет.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті файлдық сақтау орны орналасқан [жобаны](/kz/tools-for-using-services/account/concepts/projects) таңдаңыз.
1. **Бұлтты есептеулер** → **Файлдық сақтау орны** бөліміне өтіңіз.
1. Қажетті сақтау орны үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Жою** тармағын таңдаңыз.
1. **Растау** батырмасын басыңыз.

Файлдық сақтау орнымен бірге ол үшін жасалған желі де бір уақытта жойылады.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#1_ustanovite_klient_openstack) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](/kz/tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Manila клиенті [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#openstack-install-package) көз жеткізіңіз.
1. Файлдық сақтау орнын жою үшін келесі команданы орындаңыз:

   ```console
   openstack share delete <ХРАНИЛИЩЕ>
   ```

   Мұнда `<ХРАНИЛИЩЕ>` — жойылуы қажет файлдық сақтау орнының атауы немесе идентификаторы.

1. Файлдық сақтау орнының желісін жою үшін келесі команданы орындаңыз:

   ```console
   openstack share network delete <ID_СЕТИ>
   ```

   Мұнда `<ID_СЕТИ>` — жойылуы қажет файлдық сақтау орны желісінің идентификаторы.

</tabpanel>
</tabs>
