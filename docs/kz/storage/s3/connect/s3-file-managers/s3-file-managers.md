# Файлдық менеджерлер {params[number=1;position=prefix;anchor=s3-connect-file-managers]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage объекттерді файлдық менеджерлер көмегімен басқаруды қолдайды. Мұндай менеджерлер сақтау орнының объекттерімен құрылғыңыздың директориялары мен файлдары сияқты жұмыс жасауға мүмкіндік береді. Бұл көптеген файлдармен немесе бірнеше сақтау орнымен бір мезгілде жұмыс істеу үшін ыңғайлы.

## CyberDuck {params[number=1.1;position=prefix;anchor=s3-connect-file-managers-cyberduck]}

CyberDuck әртүрлі сақтау орындарына бір мезгілде қосылуға мүмкіндік береді. Әрбір қосылу жеке терезеде ашылады. Файлдарды құрылғы мен сақтау орнының арасында да, әртүрлі сақтау орындарының немесе бір сақтау орнының бакеттерінің арасында да көшіруге болады. macOS және Windows үшін қолжетімді.

1. VK Cloud жеке кабинетінде VK Object Storage үшін [аккаунт пен қол жеткізу кілтін жасаңыз](../../instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key). Құпия қол жеткізу кілтін (**Secret Key**) сақтаңыз.
1. CyberDuck қолданбасын [орнатыңыз](https://cyberduck.io/download).
1. Объектілік сақтау орнына қосылымды баптаңыз:

   1. **Жаңа қосылым** түймесін басыңыз.
   1. Қосылым параметрлерін көрсетіңіз:

      - Қосылым түрі: `Amazon S3`.
      - **Сервер**: аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес домендік атауды көрсетіңіз.

        - `hb.vkcloud-storage.ru` немесе `hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
        - `hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

      - **Порт**: `443`.
      - **Access Key ID**: VK Object Storage аккаунтын жасау кезінде алынған қол жеткізу кілтінің идентификаторы.
      - **Secret Access Key**: VK Object Storage аккаунтын жасау кезінде алынған құпия қол жеткізу кілті. Құпия кілт **Access Key ID** өрісінде көрсеткен кілт идентификаторына сәйкес болуы тиіс.

   1. **Қосылу** түймесін басыңыз.

Сәтті қосылым нәтижесінде аккаунтқа қолжетімді бакеттер CyberDuck-та көрсетіледі.

<info>


Cyberduck арқылы жасалатын бакеттер мен объектілер әдепкі бойынша Cyberduck баптауларында көрсетілген [сақтау класына](../../concepts/about#s3-concepts-about-storage-class) және [қолжетімділік түріне](../../concepts/access/s3-acl#s3-concepts-acl-permissions) ие болады.

</info>

## WinSCP {params[number=1.2;position=prefix;anchor=s3-connect-file-managers-winscp]}

WinSCP әртүрлі сақтау орындарына бір мезгілде қосылуға мүмкіндік береді. Әрбір қосылым немесе жергілікті директория жеке вкладкада ашылады. Файлдарды құрылғы мен сақтау орнының арасында да, әртүрлі сақтау орындарының немесе бір сақтау орнының бакеттерінің арасында да көшіруге болады. Windows үшін қолжетімді.

1. VK Cloud жеке кабинетінде VK Object Storage үшін [аккаунт пен қол жеткізу кілтін жасаңыз](../../instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key). Құпия қол жеткізу кілтін (**Secret Key**) сақтаңыз.
1. WinSCP қолданбасын [орнатыңыз](https://winscp.net/eng/download.php).
1. Объектілік сақтау орнына қосылымды баптаңыз:

   1. Басты мәзірден **Вкладки** → **Подключение** → **Управление подключениями** таңдаңыз.
   1. Қосылым баптауларын көрсетіңіз:

      - **Тасымалдау хаттамасы**: `Amazon S3`;
      - **Хост атауы**: аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес домендік атауды көрсетіңіз.

        - `hb.vkcloud-storage.ru` немесе `hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
        - `hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

      - **Порт**: `443`.
      - **Қол жеткізу кілтінің идентификаторы**: VK Object Storage аккаунтын жасау кезінде алынған кілт идентификаторы.
      - **Құпия қол жеткізу кілті**: VK Object Storage аккаунтын жасау кезінде алынған құпия қол жеткізу кілті. Құпия кілт **Қол жеткізу кілтінің идентификаторы** өрісінде көрсеткен кілт идентификаторына сәйкес болуы тиіс.

   1. **Кіру** түймесін басыңыз.

Сәтті қосылым нәтижесінде аккаунтқа қолжетімді бакеттер WinSCP вкладкасында көрсетіледі.

<info>


WinSCP арқылы жасалатын бакеттерде `Hotbox` [сақтау класы](../../concepts/about#s3-concepts-about-storage-class) болады. WinSCP арқылы жасалатын объекттерде бакеттен мұраланған сақтау класы болады.

</info>

## Диск-О: {params[number=1.3;position=prefix;anchor=s3-connect-file-managers-disk-o]}

Диск-О: әртүрлі сақтау орындарына бір мезгілде қосылуға мүмкіндік береді. Әрбір қосылым жергілікті файлдық жүйеде жеке диск ретінде ашылады. Диск-О: бүкіл VK Object Storage-ға емес, бакетке қосылады. Бірнеше бакетпен жұмыс істеу үшін жеке қосылымдар жасау қажет. Файлдарды құрылғы мен сақтау орнының арасында да, әртүрлі сақтау орындарының немесе бір сақтау орнының бакеттерінің арасында да көшіруге болады. macOS және Windows үшін қолжетімді.

1. VK Cloud жеке кабинетінде VK Object Storage үшін [аккаунт пен қол жеткізу кілтін жасаңыз](../../instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key). Құпия қол жеткізу кілтін (**Secret Key**) сақтаңыз.
1. Қажетті бакетті таңдаңыз немесе [жаңа бакет жасаңыз](../../instructions/buckets/create-bucket#s3-instructions-create-bucket).
1. Диск-О: қолданбасын [орнатыңыз](https://disk-o.cloud/ru).
1. Объектілік сақтау орнының бакетіне қосылымды баптаңыз:

   1. **Подключить** түймесін басыңыз.
   1. **MSC S3** таңдаңыз.
   1. Қосылым баптауларын көрсетіңіз:

      - **Сақтау орнын таңдаңыз**: Hotbox [сақтау класы](../../concepts/about#s3-concepts-about-storage-class) бар бакет үшін `Горячие данные`, Icebox [сақтау класы](../../concepts/about#s3-concepts-about-storage-class) бар бакет үшін `Холодные данные`;
      - **Бакетті енгізіңіз**: бар бакеттің атауы.
      - **Access Key**: VK Object Storage аккаунтын жасау кезінде алынған кілт идентификаторы.
      - **Secret Key**: VK Object Storage аккаунтын жасау кезінде алынған құпия қол жеткізу кілті. Құпия кілт **Access Key** өрісінде көрсеткен кілт идентификаторына сәйкес болуы тиіс.

   1. **Подключить** түймесін басыңыз.

Сәтті қосылым нәтижесінде бакет объекттері жергілікті файлдық жүйеде және Диск-О: жылдам қол жеткізу терезесінде қолжетімді болады. Бакетте объекттер болмаса, қосылған диск бос болады. Диск директориясына 1 ГБ-ға дейінгі файл қосыңыз және VK Cloud жеке кабинеты арқылы бакетте объект пайда болғанын тексеріңіз.

<info>


Диск-О: арқылы жасалатын объекттерде бакеттен мұраланған [сақтау класы](../../concepts/about#s3-concepts-about-storage-class) болады.

</info>

## s3fs {params[number=1.4;position=prefix;anchor=s3-connect-file-managers-s3fs]}

s3fs файлдық менеджері бакетті FUSE арқылы монтауға және VK Object Storage объекттерімен жергілікті файлдық жүйеңізде немесе CLI арқылы жұмыс жасауға мүмкіндік береді. Linux, macOS, Windows және FreeBSD үшін қолжетімді.

1. VK Cloud жеке кабинетінде VK Object Storage үшін [аккаунт пен қол жеткізу кілтін жасаңыз](../../instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key). Құпия қол жеткізу кілтін (**Secret Key**) сақтаңыз.
1. Қажетті бакетті таңдаңыз немесе [жаңа бакет жасаңыз](../../instructions/buckets/create-bucket#s3-instructions-create-bucket).
1. s3fs орнатыңыз.

   <tabs>
   <tablist>
   <tab>Debian 9 немесе одан жаңа</tab>
   <tab>Ubuntu 16.04 немесе одан жаңа</tab>
   <tab>CentOS 7 немесе одан жаңа</tab>
   <tab>SUSE 12 және openSUSE 42.1</tab>
   <tab>macOS</tab>
   </tablist>
   <tabpanel>
   
   

   Командалы орындаңыз:

   ```console
   sudo apt install s3fs
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   Командалы орындаңыз:

   ```console
   sudo apt install s3fs
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   EPEL-де команданы орындаңыз:

   ```console
   sudo yum install epel-release
   sudo yum install s3fs-fuse
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   Командалы орындаңыз:

   ```console
   sudo zypper install s3fs
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   Homebrew-та команданы орындаңыз:

   ```console
   brew cask install osxfuse
   brew install s3fs
   ```

   
   
   </tabpanel>
   </tabs>

1. Объектілік сақтау орнына қосылымды баптаңыз:

   1. Кілт идентификаторын және құпия кілтті `<КІЛТ_ИДЕНТИФИКАТОРЫ>:<ҚҰПИЯ_КІЛТ>` форматында `~/.passwd-s3fs` файлына сақтаңыз:

      ```console
      echo <КІЛТ_ИДЕНТИФИКАТОРЫ>:<ҚҰПИЯ_КІЛТ> >  ~/.passwd-s3fs
      ```

   1. `~/.passwd-s3fs` файлына қол жеткізуді шектеңіз:

      ```console
      chmod 600  ~/.passwd-s3fs
      ```

   1. Бакет монтаилетін директорияны таңдаңыз және осы директорияға оқу және жазу құқықтарының бар екеніне көз жеткізіңіз.
   1. Командалы орындаңыз:

      ```console
      s3fs <БАКЕТ_АТАУЫ> <ЖОЛ> -o passwd_file=~/.passwd-s3fs -o url=<ENDPOINT_URL> -o use_path_request_style
      ```
      Мұнда:

      - `<БАКЕТ_АТАУЫ>` — VK Object Storage-тағы бакеттің атауы;
      - `<ЖОЛ>` — бакеттің мазмұны көрсетілетін директорияға дейінгі жергілікті файлдық жүйедегі жол;
      - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

        - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
        - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
        

Егер қосылым сәтті өтсе, `<ЖОЛ>` директориясында қосылған бакеттің барлық объекттері көрсетілуі тиіс. Бакетте объекттер болмаса, директория бос болады. Директорияға 1 ГБ-ға дейінгі файл қосыңыз және VK Cloud жеке кабинеты арқылы бакетте объект пайда болғанын тексеріңіз.

<info>


s3fs арқылы жасалатын объекттерде бакеттен мұраланған [сақтау класы](../../concepts/about#s3-concepts-about-storage-class) болады.

</info>