# diskimage-builder көмегімен бейнесін жасау {params[number=1;position=prefix;anchor=iaas-diskimage-builder]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Қолдау көрсетілетін бейнелердің тізімі `diskimage-builder` утилитасының [ресми құжаттамасында](https://docs.openstack.org/diskimage-builder/latest/user_guide/supported_distros.html) қолжетімді.

Мысал ретінде openSUSE Leap 15.6 ОС бар ВМ бейнелерін жасау және баптау қарастырылады. Барлық әрекеттер Ubuntu ОС бар жергілікті компьютерде орындалады.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=iaas-diskimage-builder-preparatory-steps]}

1. Компьютеріңізде кемінде 3 ГБ дискілік орынды босатыңыз.
1. Компьютерді интернетке қолжетімді желіге қосыңыз.

## 1. Қажетті бағдарламалық жасақтаманы орнатыңыз {params[number=1.2;position=prefix;anchor=iaas-diskimage-builder-install-software]}

1. Python-жинақтарына қолдау көрсетуді баптаңыз:

   ```console
   sudo apt update
   sudo apt -y install python3-pip curl
   ```

1. [QEMU](https://www.qemu.org/) утилиталарын ұсынатын `qemu-utils` пакетін орнатыңыз:

   ```console
   sudo apt install qemu-utils
   ```

1. Python виртуалды ортасын құруға арналған `virtualenv` қосымшасын [ресми құжаттамада](https://virtualenv.pypa.io/en/latest/installation.html) сипатталғандай орнатыңыз.
1. Компьютеріңізге орнатылған Python нұсқасын анықтаңыз:

   ```console
   python3 --version
   ```

1. Python виртуалды ортасын құрыңыз және белсендіріңіз, командаларды ретімен орындаңыз:

   ```console
   virtualenv -p python<PYTHON_НҰСҚАСЫ> venv_py<PYTHON_НҰСҚАСЫ>
   source venv_py<PYTHON_НҰСҚАСЫ>/bin/activate
   ```

1. `diskimage-builder` утилитасын орнатыңыз:

   ```console
   pip install git+https://opendev.org/openstack/diskimage-builder.git
   ```

## 2. openSUSE Leap ОЖ бар ВМ бейнесін жинаңыз {params[number=1.3;position=prefix;anchor=iaas-diskimage-builder-image-build]}

Команданы орындаңыз:

```console
DIB_RELEASE=15.6 disk-image-create -t raw -o opensuse-15.6.raw vm opensuse
```

RAW пішіміндегі ВМ бейнесі бар `opensuse-15.6.raw` файлы жасалады.

<info>


Қалаған қасиеттері бар ВМ бейнесін жинау үшін `disk-image-create` командасының қосымша аргументтерін пайдаланыңыз. Толығырақ [ресми құжаттамада](https://docs.openstack.org/diskimage-builder/latest/user_guide/building_an_image.html).

</info>

## 3. Бейнесін VK Cloud жүктеңіз {params[number=1.4;position=prefix;anchor=iaas-diskimage-builder-image-upload]}

1. OpenStack клиенті [орнатылғанын](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) тексеріңіз және VK Cloud жобасында [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. `opensuse-15.6.raw` бейнесін `Opensuse` атауымен VK Cloud жүктеңіз:

   ```console
   openstack image create \
       --progress \
       --private \
       --container-format bare \
       --disk-format raw \
       --file opensuse-15.6.raw \
       --property store=s3 \
       --property hw_qemu_guest_agent=True \
       --property os_require_quiesce=yes \
       --property mcs_name='Opensuse' \
       Opensuse
   ```

   Мұнда `--property <КЛЮЧ>=<МӘН>` түріндегі аргументтер бейнесіне {[метатегтер](../../../../computing/iaas/instructions/images/image-metadata#iaas-image-metadata) тағайындау үшін пайдаланылады.

## 4. Образдың сәтті жүктелгенін тексеріңіз {params[number=1.5;position=prefix;anchor=iaas-diskimage-builder-download-success]}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) в личный кабинет VK Cloud.
1. **Бұлтты есептеулер** → **Образдар** бөліміне өтіңіз.
1. Тізімде `Opensuse` атауы бар образдың бар екеніне көз жеткізіңіз.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.6;position=prefix;anchor=iaas-diskimage-builder-image-delete]}

Жүктелген бейне сізге енді қажет болмаса, оны [жойыңыз](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-delete).