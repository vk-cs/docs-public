# Образдардың метатегтері {params[number=1;position=prefix;anchor=iaas-image-metadata]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Образда виртуалды машина мен қонақ операциялық жүйесінің конфигурациясына әсер ететін метатегтер болуы мүмкін. Метатегтер образды жасау немесе өңдеу кезінде беріледі.

## Қолдау көрсетілетін образ метатегтері {params[number=1.1;position=prefix;anchor=iaas-image-metadata-supported]}

ВМ образдарының метатег түрлері:

- `os_*`: қонақ операциялық жүйесінің (ОЖ) баптаулары;
- `hw_*`: виртуалды машинаның баптаулары;
- `mcs_*`: VK Cloud жеке кабинетінде сұрыптау үшін пайдаланылатын ВМ қасиеттері;
- образбен жұмыс істеуге әсер ететін қалған метатегтер.

| Атауы | Сипаттамасы | Әдепкі мәні |
| --- | -------- | --- |
| `os_type` | Образдан жасалатын виртуалды машинаның ішіндегі қонақ ОЖ түрі. ВМ конфигурациясына әсер етеді. Мысалы, Windows үшін қонақ ОЖ-нің тұрақтылығы мен өнімділігін жақсарту үшін гипервизордың арнайы мүмкіндіктері қосылады | ОЖ-ге байланысты |
| `mcs_os_type` | ВМ ішіндегі қонақ ОЖ түрі. Жеке кабинетте сұрыптау үшін пайдаланылады | |
| `os_distro` | Образдан жасалатын виртуалды машинаның ішіндегі қонақ ОЖ дистрибутиві. ВМ конфигурациясына, мысалы, виртуалды желілік құрылғылар түрлеріне әсер етеді | |
| `mcs_os_distro` | ВМ ішіндегі қонақ ОЖ дистрибутиві. Жеке кабинетте сұрыптау үшін пайдаланылады | |
| `os_version` | Виртуалды машинаның ішіндегі қонақ ОЖ нұсқасы | |
| `mcs_os_version` | ВМ ішіндегі қонақ ОЖ нұсқасы. Жеке кабинетте сұрыптау үшін пайдаланылады | |
| `os_admin_user` | Қонақ ОЖ ішіндегі әкімші құқықтары бар пайдаланушы; құпиясөзді [жеке кабинет](../../vm/vm-manage#iaas-vm-manage-password) арқылы орнатуға болады | |
| `os_require_quiesce` | Қосылған дискілердің снимоктарын түсіру алдында файлдық жүйені тоқтатуға жауап беретін белгі. Егер `yes` болса, онда файлдық жүйені тоқтату сәтсіз болған жағдайда снимоктарды жасау операциясы тоқтатылады | `no` |
| `hw_qemu_guest_agent` | Қонақ ОЖ ішіндегі QEMU агентінің бар болу белгісі. Егер `True` болса, пайдаланушы құпиясөзін өзгерту және резервтік көшіру үшін файлдық жүйені тоқтату мүмкіндіктерін қолжетімді етеді | `False` |
| `hw_video_model` | Қонақ ОЖ үшін эмуляцияланатын бейнеадаптер моделі. vGPU бар ВМ-дегі Windows образдары үшін `none` мәні қажет, өйткені эмуляцияланатын бейнеадаптер vGPU-мен қақтығысады | Гипервизорға байланысты |
| `mcs_name` | Жеке кабинет пайдаланушысына көрсетілетін образ атауы | |

### os_distro және os_version толтыру {params[number=1.1.1;position=prefix;anchor=iaas-image-metadata-find-param]}

`os_distro` және `os_version` метатегтерінің мәндерін табу үшін, мысалы, еркін [libosinfo](https://libosinfo.org) БҚ-сын пайдаланыңыз:

1. Компьютеріңізге сәйкес келетін libosinfo-пен жұмыс істеуге арналған пакетті орнатыңыз, мысалы:

    - ОЖ Ubuntu 22.04 үшін [libosinfo-1.0-0](https://installati.one/install-libosinfo-1.0-0-ubuntu-22-04/);
    - ОЖ Ubuntu 24.04 LTS үшін [libosinfo-bin](https://linux-packages.com/ubuntu-24-04/package/libosinfo-bin).

   Пакет аясында компьютерге libosinfo деректер базасының көшірмесі орнатылады.

1. Мысалы, Ubuntu 24.XX сияқты сізді қызықтыратын ОЖ туралы деректерді libosinfo ішінен сұраңыз, ол үшін мына команданы орындаңыз:

   ```console
   osinfo-query os | grep -i ubuntu24
   ```

   Команда шығысының мысалы:

   | Short ID | Name | Version | Сайтқа сілтеме |
   |-|-|-|-|
   | ubuntu24.04 | Ubuntu 24.04 LTS | 24.04 | http://ubuntu.com/ubuntu/24.04 |
   | ubuntu24.10 | Ubuntu 24.10 | 24.10 | http://ubuntu.com/ubuntu/24.10 |

    1. `os_distro` метатегін анықтау үшін `Short ID` мәнін, ал `os_version` метатегі үшін `Version` мәнін пайдаланыңыз.

<info>


Егер libosinfo деректер базасының жергілікті көшірмесінде ОЖ-нің қажетті нұсқасы туралы мәліметтер табылмаса, көшірме ескірген болуы мүмкін. libosinfo-пен жұмыс істеуге арналған пакетті жаңартып көріңіз.

</info>

## Метатегті орнату {params[number=1.2;position=prefix;anchor=iaas-image-metadata-install]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Тізімнен образдың `ID` мәнін алыңыз:

   ```console
   openstack image list
   ```

1. Қажетті образ туралы толық ақпаратты алыңыз:

   ```console
   openstack image show <ID_ОБРАЗА>
   ```

   Тағайындалған метатегтер `properties` жолында көрсетіледі.

1. Метатегті орнатыңыз:

   ```console
   openstack image set --property <ИМЯ_МЕТАТЕГА>=<ЗНАЧЕНИЕ> <ID_ОБРАЗА>
   ```

</tabpanel>
</tabs>

<details>
<summary>`virtio` драйверлері бар Windows ВМ образы үшін метатегтерді орнату мысалы</summary>


1. Windows ОЖ нұсқасын анықтаңыз:

   ```shell
   systeminfo
   ```

1. Жоғарыдағы кестеден `os_distro` метатегі үшін қажетті `Short ID` мәнін таңдаңыз.
1. [Жасаңыз](../images-manage) образ.
1. Метатегтерді орнатыңыз:

   ```shell
   openstack image set --property <ИМЯ_МЕТАТЕГА>=<ЗНАЧЕНИЕ> <ID_ОБРАЗА>
   ```

   Мысал:

   ```shell
   openstack image set --property os_type="windows" --property os_distro="win2k16" --property os_require_quiesce="yes" --property hw_vif_model="virtio" <ID_ОБРАЗА>
   ```

1. Образ туралы ақпаратты тексеріңіз:

   ```console
   openstack image show <ID_ОБРАЗА>
   ```

   Нәтиже мысалы:

   ```shell
   | properties | hw_vif_model=virtio, os_distro=win2k16, os_require_quiesce=yes, os_type=windows |
   ```
</details>

## Метатегті жою {params[number=1.3;position=prefix;anchor=iaas-image-metadata-delete]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Тізімнен образдың `ID` мәнін алыңыз:

   ```console
   openstack image list
   ```

1. Қажетті образ туралы толық ақпаратты алыңыз:

   ```console
   openstack image show <ID_ОБРАЗА>
   ```

   Тағайындалған метатегтер `properties` жолында көрсетіледі.

1. Метатегті жойыңыз:

   ```console
   openstack image unset --property <ИМЯ_МЕТАТЕГА> <ID_ОБРАЗА>
   ```

</tabpanel>
</tabs>
