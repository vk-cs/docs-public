# Кілттік жұптарды басқару {params[number=1;position=prefix;anchor=vk-cloud-account-manage-keypairs]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Кілттік жұптар [виртуалды машинаға SSH арқылы қосылу](../../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) үшін пайдаланылады. Кілттік жұп ашық және жеке кілттерден тұрады: ашық кілт ВМ-де орналастырылады, ал жеке кілт пайдаланушыда сақталады.

## Кілттік жұп туралы ақпаратты қарау {params[number=1.1;position=prefix;anchor=vk-cloud-account-manage-keypairs-view]}

<tabs>
<tablist>
<tab>VK Cloud Аккаунт</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://cloud.vk.ru/account) VK Cloud аккаунтына.
1. **SSH кілттік жұптары** бөліміне өтіңіз.
1. Қажетті кілттік жұптың атауын басыңыз. Ол туралы ақпарат көрсетіледі.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../cli/openstack-cli#openstack-install) көз жеткізіп, жобада [аутентификациядан өтіңіз](../../../../cli/openstack-cli#openstack-authorize).
1. Команданы орындаңыз:

   ```console
   openstack keypair show <КІЛТТІК_ЖҰП_АТАУЫ>
   ```

<info>


Тек ашық кілт туралы деректерді шығару үшін командаға `--public-key` опциясын қосыңыз.

</info>

</tabpanel>
</tabs>

## Кілттік жұп жасау {params[number=1.2;position=prefix;anchor=vk-cloud-account-manage-keypairs-create]}

<tabs>
<tablist>
<tab>VK Cloud Аккаунт</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://cloud.vk.ru/account) VK Cloud аккаунтына.
1. **SSH кілттік жұптары** бөліміне өтіңіз.
1. **SSH кілтін қосу** түймесін басыңыз.
1. Кілттің атауын енгізіп, **Кілт жасау** түймесін басыңыз.

   Жеке кілт жергілікті құрылғыға жүктеледі.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../cli/openstack-cli#openstack-install) көз жеткізіп, жобада [аутентификациядан өтіңіз](../../../../cli/openstack-cli#openstack-authorize).
1. Команданы орындаңыз:

   ```console
   openstack keypair create
   ```

1. Экранда көрсетілетін жеке кілтті `.pem` кеңейтімі бар файлға сақтаңыз.

</tabpanel>
</tabs>

## Бар кілтті импорттау {params[number=1.3;position=prefix;anchor=vk-cloud-account-manage-keypairs-import]}

<tabs>
<tablist>
<tab>VK Cloud Аккаунт</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://cloud.vk.ru/account) VK Cloud аккаунтына.
1. **SSH кілттік жұптары** бөліміне өтіңіз.
1. **SSH кілтін қосу** түймесін басыңыз.
1. **Кілтті импорттау** түймесін басыңыз.
1. Ашылған терезеде өрістерді толтырыңыз:

   - **Кілт атауы**: жасалатын кілттік жұптың атауын көрсетіңіз.
   - **Ашық кілт**: ашық кілттің `ssh-rsa` мазмұнын қойыңыз.

1. **Кілтті импорттау** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Кілттік жұпты жергілікті жасау үшін GitLab-тың [ресми құжаттамасын](https://github.com/gitlabhq/gitlabhq/blob/master/doc/user/ssh.md#generate-an-ssh-key-pair) пайдаланыңыз.
1. OpenStack клиенті [орнатылғанына](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіп, жобада [аутентификациядан өтіңіз](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Команданы орындаңыз:

   ```console
   openstack keypair create --public-key <АШЫҚ_КІЛТ_ФАЙЛЫНЫҢ_ЖОЛЫ> <КІЛТТІК_ЖҰП_АТАУЫ>
   ```

</tabpanel>
</tabs>

## Кілттік жұпты қалпына келтіру {params[number=1.4;position=prefix;anchor=vk-cloud-account-manage-keypairs-restore]}

<err>


Жеке кілтті қалпына келтіру мүмкін емес! Жаңа кілттік жұп жасап, ашық кілтті ВМ-ге жүктеңіз.

</err>

Кілттік жұпты пайдаланып Linux виртуалды машинасына SSH арқылы қолжетімділікті қалпына келтіру үшін [ВМ-ды басқару](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-recovery-access-key) мақаласындағы нұсқаулықты пайдаланыңыз.

## Кілттік жұпты жою {params[number=1.5;position=prefix;anchor=vk-cloud-account-manage-keypairs-delete]}

<tabs>
<tablist>
<tab>VK Cloud Аккаунт</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болса, бірнеше кілттік жұпты жалаушалар арқылы таңдап, бірден жоюға болады.

1. [Өтіңіз](https://cloud.vk.ru/account) VK Cloud аккаунтына.
1. **SSH кілттік жұптары** бөліміне өтіңіз.
1. Жойылатын объект жолындағы ![trash-icon](../../../../../assets/trash-icon.svg "inline") белгішесін басыңыз.
1. Жоюды растаңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіп, жобада [аутентификациядан өтіңіз](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Команданы орындаңыз:

   ```console
   openstack keypair delete <КІЛТТІК_ЖҰП_АТАУЫ>
   ```

</tabpanel>
</tabs>
