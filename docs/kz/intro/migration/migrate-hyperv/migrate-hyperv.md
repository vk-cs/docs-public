# Hyper-V ВМ-ді VK Cloud ішіне көшіру {params[number=1;position=prefix;anchor=migration-migrate-hyperv]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## 1. Көшіру мүмкіндігін тексеріңіз {params[number=1.1;position=prefix;anchor=migration-migrate-hyperv-check]}

Hyper-V виртуалды машинасы келесі талаптарға сай болуы керек:

- ВМ операциялық жүйесінің архитектурасы 64 бит болуы керек;
- ағымдағы пайдаланушының әкімші құқықтары болуы керек;
- ВМ-ге кемінде бір диск қосылған болуы керек;
- ВМ BIOS эмуляциясын пайдалануы керек.

<info>


UEFI эмуляциясы бар ВМ-ді көшіру үшін [Хайстекс](../migrate-hstx-mr) пайдаланыңыз немесе деректерді BIOS эмуляциясы бар жаңа Hyper-V виртуалды машинасына көшіріңіз.

</info>

## 2. ВМ-ді көшіруге дайындаңыз {params[number=1.2;position=prefix;anchor=migration-migrate-hyperv-vm-prepare]}

<tabs>
<tablist>
<tab>Linux</tab>
<tab>Windows</tab>
</tablist>
<tabpanel>



1. Жүйеде VirtIO драйверлерінің бар-жоғын [тексеріңіз](../check-virtio).
1. QEMU Guest Agent бар-жоғын тексеріңіз:

   ```console
   systemctl status qemu-guest-agent
   ```

   Қажет болса, [орнатыңыз](https://pve.proxmox.com/wiki/Qemu-guest-agent) QEMU Guest Agent.

</tabpanel>
<tabpanel>



1. [Орнатыңыз](https://github.com/virtio-win/virtio-win-pkg-scripts/blob/master/README.md) VirtIO драйверлерін.
1. [Орнатыңыз](https://pve.proxmox.com/wiki/Qemu-guest-agent) QEMU Guest Agent.
1. Windows тізіліміне драйверлер туралы ақпаратты қосыңыз:

   1. [Жүктеп алыңыз](http://migration.platform9.com.s3-us-west-1.amazonaws.com/virtio.reg) Virtio Registry File.
   1. Файлды іске қосып, тізілімге өзгерістер енгізуге рұқсат беріңіз.

</tabpanel>
</tabs>

## 3. Виртуалды машинаны экспорттаңыз {params[number=1.3;position=prefix;anchor=migration-migrate-hyperv-export]}

<tabs>
<tablist>
<tab>Hyper-V диспетчері</tab>
<tab>PowerShell</tab>
</tablist>
<tabpanel>



1. Виртуалды машинаны тоқтатыңыз.
1. Hyper-V диспетчерін іске қосыңыз.
1. Қажетті виртуалды машинаны тінтуірдің оң жақ батырмасымен шертіп, **Экспорт** тармағын таңдаңыз.
1. ВМ файлдарын орналастыратын орынды таңдап, **Экспорт** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. Виртуалды машинаны тоқтатыңыз.
1. PowerShell-ды әкімші атынан іске қосыңыз.
1. Келесі команданы орындаңыз:

   ```shell
   Export-VM -Name <имя виртуальной машины> -Path <путь для экспорта файлов>
   ```

</tabpanel>
</tabs>

## 4. ВМ образын VK Cloud ішіне импорттаңыз {params[number=1.4;position=prefix;anchor=migration-migrate-hyperv-image-import]}

Үлкен файлдарды веб-интерфейс өңдеу кезінде туындауы мүмкін қателерді болдырмау үшін виртуалды машина образын жүктеу үшін OpenStack CLI пайдаланыңыз.

1. OpenStack клиенті [орнатылғанына](../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Экспорт нәтижесінде алынған `.vhdx` файлын RAW форматына [түрлендіріңіз](../../../computing/iaas/how-to-guides/packer#iaas-packer-convert-image).
1. Файлды VK Cloud ішіндегі бар жобаға жүктеңіз:

   ```console
   openstack image create --private --container-format bare --disk-format raw --property store=s3 --file <путь_к_файлу.raw> <название_образа>
   ```

   Егер виртуалды машина резервтік көшіруді қолдауы керек болса, `.raw` файлын қонақ агентінің бар екенін көрсететін метадеректермен жүктеңіз:

   ```console
   openstack image create --private --container-format bare --disk-format raw --file <путь_к_файлу.raw> --property hw_qemu_guest_agent=yes --property store=s3 --property os_require_quiesce=yes <название_образа>
   ```

1. Образдың VK Cloud [жеке кабинетінде](https://kz.cloud.vk.kz/app/) **Бұлттық есептеулер → Образдар** бөлімінде немесе CLI арқылы жүктелгенін тексеріңіз:

   ```console
   openstack image list
   ```

   Образ тізімде пайда болып, `ACTIVE` мәртебесіне ие болуы керек.

<warn>


Жүктелген образдан ВМ жасағанда, диск өлшемін образ өлшемінен 25%-ға үлкен етіп таңдаңыз, себебі ол сығылған түрде сақталады.

</warn>
