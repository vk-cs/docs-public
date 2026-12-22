# Файлдық қойманы қосу және ажырату {params[number=1;position=prefix;anchor=iaas-fs-connect]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Файлдық қоймаларды қосу және ажырату, деректерді жазу және оқу тек VK Cloud виртуалды машиналарында қолжетімді.

## Файлдық қойманы қосу {params[number=1.1;position=prefix;anchor=iaas-fs-connect-mount]}

Файлдық қойманы қосу тәсілі виртуалды машинаның операциялық жүйесіне, [Windows](#iaas-fs-connect-mount-windows) немесе [Linux](#iaas-fs-connect-mount-linux), сондай-ақ қойманы жасау кезінде таңдалған протоколға байланысты.

### Windows {params[number=1.1.1;position=prefix;anchor=iaas-fs-connect-mount-windows]}

<tabs>
<tablist>
<tab>NFS протоколы</tab>
<tab>CIFS протоколы</tab>
</tablist>
<tabpanel>



Windows жүйесінде файлдық қойманы NFS протоколы арқылы Windows Server компоненті — NFS үшін клиент көмегімен қосуға болады.

1. VK Cloud виртуалды машинасына [қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect/vm-connect-win).
1. NFS үшін клиентті Сервер диспетчері интерфейсінен немесе PowerShell көмегімен орнатыңыз:

   <tabs>
   <tablist>
   <tab>Сервер диспетчері</tab>
   <tab>PowerShell</tab>
   </tablist>
   <tabpanel>
   
   

   1. Сервер диспетчерін ашып, **Басқару** мәзірінен **Рөлдер мен компоненттерді қосу** тармағын таңдаңыз.
   1. **Орнату түрі** бөліміне өтіп, **Рөлдер мен компоненттерді орнату** опциясын таңдап, **Келесі** батырмасын басыңыз.
   1. **Компоненттер** бөліміне өтіп, тізімнен **NFS үшін клиент** тармағын таңдаңыз.
   1. Сол тізімде **Серверлерді қашықтан басқару құралдары → Рөлдерді басқару құралдары → Файлдық қызметтер құралдары** опцияларын ашып, **NFS басқару құралдарына арналған қызметтер** тармағын таңдаңыз. **Келесі** батырмасын басыңыз.
   1. Барлық қажетті компоненттердің таңдалғанын тексеріп, **Орнату** батырмасын басыңыз.
   1. Орнатудың аяқталуын күтіп, серверді қайта жүктеңіз.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. NFS үшін клиентті және NFS басқару құралдарына арналған қызметтерді орнатыңыз:

      ```console
      Install-WindowsFeature NFS-Client, RSAT-NFS-Admin
      ```

   1. Орнатудың аяқталуын күтіп, серверді қайта жүктеңіз.

   
   
   </tabpanel>
   </tabs>

1. Клиент баптауларын Сервер диспетчері арқылы өзгертіңіз:

   1. **Құралдар** мәзірінен **NFS үшін қызметтер** тармағын таңдаңыз.
   1. **NFS үшін клиент** тармағын таңдап, **Қасиеттер терезесін көрсету** белгішесін басыңыз.
   1. Қажетті баптауларды орнатыңыз.

1. Файлдық қойманы қосыңыз:

   ```console
   mount <ТОЧКА_ПОДКЛЮЧЕНИЯ> <БУКВА_ДИСКА>:
   ```

   Мұнда:

   - `<ТОЧКА_ПОДКЛЮЧЕНИЯ>` — файлдық қойманың мекенжайы. Оны білу үшін файлдық қойма туралы ақпаратты [қараңыз](../fs-operations#iaas-fs-operations-info-view).
   - `<БУКВА_ДИСКА>` — басқа дискілер қолданбайтын бас латын әрпі.

</tabpanel>
<tabpanel>



1. VK Cloud виртуалды машинасына [қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect/vm-connect-win).
1. Файлдық қойманы қосыңыз:

   ```console
   net use <БУКВА_ДИСКА>: <ТОЧКА_ПОДКЛЮЧЕНИЯ>
   ```

   Мұнда:

   - `<ТОЧКА_ПОДКЛЮЧЕНИЯ>` — файлдық қойманың мекенжайы. Оны білу үшін файлдық қойма туралы ақпаратты [қараңыз](../fs-operations#iaas-fs-operations-info-view).
   - `<БУКВА_ДИСКА>` — басқа дискілер қолданбайтын бас латын әрпі.

</tabpanel>
</tabs>

### Linux {params[number=1.1.2;position=prefix;anchor=iaas-fs-connect-mount-linux]}

<tabs>
<tablist>
<tab>NFS протоколы</tab>
<tab>CIFS протоколы</tab>
</tablist>
<tabpanel>



1. VK Cloud виртуалды машинасына [қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect/vm-connect-nix).
1. NFS протоколымен жұмыс істеуге арналған пакетті орнатыңыз:

   <tabs>
   <tablist>
   <tab>apt</tab>
   <tab>dnf</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt-get install nfs-common
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf install nfs-utils
   ```
   
   
   </tabpanel>
   </tabs>

1. Қойманы монтаждауға арналған директорияны жасаңыз:

   ```console
   mkdir <ИМЯ_ДИРЕКТОРИИ>
   ```

1. Файлдық қойманы қосыңыз:

   ```console
   mount -t nfs <ТОЧКА_ПОДКЛЮЧЕНИЯ> ./<ИМЯ_ДИРЕКТОРИИ>
   ```

   Мұнда:

   - `<ТОЧКА_ПОДКЛЮЧЕНИЯ>` — файлдық қойманың мекенжайы. Оны білу үшін файлдық қойма туралы ақпаратты [қараңыз](../fs-operations#iaas-fs-operations-info-view).
   - `<ИМЯ_ДИРЕКТОРИИ>` — бұрын жасалған директорияның атауы.

</tabpanel>
<tabpanel>



1. VK Cloud виртуалды машинасына [қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect/vm-connect-nix).
1. CIFS протоколымен жұмыс істеуге арналған пакетті орнатыңыз:

   <tabs>
   <tablist>
   <tab>apt</tab>
   <tab>dnf</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo apt install -y cifs-utils
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf install cifs-utils
   ```
   
   
   </tabpanel>
   </tabs>

1. Қойманы монтаждауға арналған директорияны жасаңыз:

   ```console
   mkdir <ИМЯ_ДИРЕКТОРИИ>
   ```

1. Файлдық қойманы қосыңыз:

   ```console
   sudo mount -o user=,password= -t cifs <ТОЧКА_ПОДКЛЮЧЕНИЯ> ./<ИМЯ_ДИРЕКТОРИИ>
   ```

   Мұнда:

   - `<ТОЧКА_ПОДКЛЮЧЕНИЯ>` — файлдық қойманың мекенжайы. Оны білу үшін файлдық қойма туралы ақпаратты [қараңыз](../fs-operations#iaas-fs-operations-info-view).
   - `<ИМЯ_ДИРЕКТОРИИ>` — бұрын жасалған директорияның атауы.

</tabpanel>
</tabs>

## Файлдық қойманы ажырату {params[number=1.2;position=prefix;anchor=iaas-fs-connect-unmount]}

Файлдық қойманы ажырату тәсілі виртуалды машинаның операциялық жүйесіне және қойманы жасау кезінде таңдалған протоколға байланысты.

<tabs>
<tablist>
<tab>Windows</tab>
<tab>Linux</tab>
</tablist>
<tabpanel>



1. VK Cloud виртуалды машинасына [қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect/vm-connect-win).
1. Файлдық қойманы мына команданы орындап ажыратыңыз:

   <tabs>
   <tablist>
   <tab>NFS протоколы</tab>
   <tab>CIFS протоколы</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   umount <БУКВА_ДИСКА>:
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   net use <БУКВА_ДИСКА>: /delete
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
<tabpanel>



1. VK Cloud виртуалды машинасына [қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect/vm-connect-nix).
1. Файлдық қойманы мына команданы орындап ажыратыңыз:

   <tabs>
   <tablist>
   <tab>NFS/CIFS протоколдары</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo umount <ТОЧКА_МОНТИРОВАНИЯ>
   ```
   Мұнда `<ТОЧКА_МОНТИРОВАНИЯ>` — файлдық қойма монтаждалған директория.
   
   
   </tabpanel>
   </tabs>

<info>


ВМ қайта жүктелгеннен кейін жүйе `/etc/fstab` конфигурациялық файлында көрсетілген файлдық қоймаларды автоматты түрде монтаждайды. Бұған жол бермеу үшін `/etc/fstab` файлынан осы файлдық қойма туралы жазбаны өшіріңіз.

</info>

</tabpanel>
</tabs>