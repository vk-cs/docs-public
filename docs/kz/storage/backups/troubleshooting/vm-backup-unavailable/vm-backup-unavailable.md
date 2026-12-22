# ВМді резервтік көшіру жұмыс істемейді {params[number=1;position=prefix;anchor=backup-vm-backup-unavailable]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

ВМдің резервтік көшірмесін жасау мүмкін емес:

* ВМнің контекстілік мәзірінде **Бэкап жасау** тармағы жоқ.
* Резервтік көшірме немесе резервтік көшіру жоспарын жасағанда, ВМ тізімде жоқ немесе оның аты сұр түсте көрінеді.

Мәселе келесі жағдайларда пайда болуы мүмкін:

- ВМде резервтік көшіру үшін қажетті метадеректер жоқ. Мысал: ВМ жүктелген образдан жасалған немесе Хайстекс көмегімен миграцияланған.
- Резервтік көшірме алынған сәтте дискілік жүйеге жоғары жүктеме түседі.

### Шешім {params[anchor=backup-vm-backup-unavailable-solution]}

<tabs>
<tablist>
<tab>ВМ жүктелмеген және оны қайта жасауға болады</tab>
<tab>ВМ жүктелген және оны қайта жасауға болмайды</tab>
</tablist>
<tabpanel>



1. ВМнің образына метадеректерді қосыңыз:

   ```console
   openstack image set --property hw_qemu_guest_agent="yes" --property os_require_quiesce="yes" <ID_ОБРАЗА>
   ```

1. ВМді образдан қайта жасаңыз.
1. ВМге QEMU госттік агентін орнатыңыз (`qemu-guest-agent` пакеті):

   <tabs>
   <tablist>
   <tab>Ubuntu, Debian</tab>
   <tab>CentOS</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   apt-get install qemu-guest-agent
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   yum install qemu-guest-agent
   ```

   
   
   </tabpanel>
   </tabs>

1. ВМді резервтік көшіру жұмыс істейтінін тексеріңіз. Егер мәселе сақталса, [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініңіз.

</tabpanel>
<tabpanel>



1. ВМнің дискісіне метадеректерді қосыңыз:

   ```console
   openstack volume set --image-property hw_qemu_guest_agent="yes" --image-property os_require_quiesce="yes" <ID_ДИСКА>
   ```

1. ВМнің өзіне метадеректерді қосу үшін [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініңіз. Сұраныстың орындалуын күтіңіз.
1. ВМді мәжбүрлі қайта жүктеп қосыңыз:

   1. ВМді тоқтатыңыз:

      ```console
      openstack server stop <ID_ВМ>
      ```

   1. ВМнің тоқтауын күтіп, оны қайта жүктеп қосыңыз:

      ```console
      openstack server reboot --hard <ID_ВМ>
      ```

1. ВМге QEMU госттік агентін орнатыңыз (`qemu-guest-agent` пакеті):

   <tabs>
   <tablist>
   <tab>Ubuntu, Debian</tab>
   <tab>CentOS</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   apt-get install qemu-guest-agent
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   yum install qemu-guest-agent
   ```
   
   
   </tabpanel>
   </tabs>

1. ВМді резервтік көшіру жұмыс істейтінін тексеріңіз. Егер мәселе сақталса, [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініңіз.

</tabpanel>
</tabs>