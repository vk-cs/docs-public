# Операциялық жүйелер {params[number=1;position=prefix;anchor=iaas-oper-system]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud платформасында виртуалды машинаны жасау кезінде Microsoft Windows немесе Linux тобына жататын операциялық жүйені таңдауға болады. Платформа тізімінде жоқ операциялық жүйесі бар ВМ жасау үшін қажетті ОС бар виртуалды машинаның [образ] файлын(../image-vm) пайдаланыңыз.

VK Cloud жүйесінде Windows ОС-тың серверлік нұсқаларын көшіру қолдау табады:

- Windows Server 2008 / 2008 R2;
- Windows Server 2012 / 2012 R2;
- Windows Server 2016;
- Windows Server 2019;
- Windows Server 2022.

<warn>


VK Cloud жүйесінде Windows 7 / 8 / 8.1 / 10 / 11 операциялық жүйелерін пайдалану мүмкін емес. Бұл шектеу барлық жобалар үшін белгіленген және оны алып тастау мүмкін емес.

</warn>

## Әдепкі тіркелгілік жазба {params[number=1.1;position=prefix;anchor=iaas-oper-system-default-account]}

VK Cloud образдарының операциялық жүйелерінде (VK Cloud ОС Bitrix-тен басқа) қауіпсіздік мақсатында `root` тіркелгілік жазбасы бұғатталған және әдепкі бойынша пайдалануға арналған тіркелгілік жазба қосылған.

Әдепкі тіркелгілік жазбаның атауын төмендегі тізімнен немесе [құпиясөзді орнату](../../instructions/vm/vm-manage#iaas-vm-manage-password) терезесінен көре аласыз.

<details>
<summary>Әртүрлі ОС үшін әдепкі тіркелгілік жазбалар тізімі</summary>


| Операциялық жүйе | Пайдаланушы аты |
| ---              | ---             |
| AlmaLinux        | almalinux       |
| ALT Linux        | altlinux        |
| Astra Linux      | astra           |
| Bitrix           | root            |
| CentOS           | centos          |
| Debian           | debian          |
| Fedora           | fedora          |
| FreeBSD          | freebsd         |
| openSUSE         | opensuse        |
| Ubuntu           | ubuntu          |
| РЕД ОС           | redos           |
| Windows          | Admin           |
</details>

## Лицензиялар {params[number=1.2;position=prefix;anchor=iaas-oper-system-licenses]}

VK Cloud компаниялармен жасалған келісімдер негізінде бағдарламалық қамтылымды лицензиялауға құқылы:

- Microsoft (Microsoft Services Provider License Agreement — SPLA);
- РЕД СОФТ;
- BaseALT;
- Астра Линукс.

Толығырақ — [ВМ үшін лицензиялар](/kz/computing/vm-licenses) бөлімінде.
