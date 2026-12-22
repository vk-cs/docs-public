# CLI {params[number=1;position=prefix;anchor=s3-connect-cli]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage командалық жол интерфейсі арқылы сервисті басқаруды қолдайды.

## {var(s3}) қосылуын баптау {params[number=1.1;position=prefix;anchor=s3-connect-cli-configure]}

1. VK Cloud жеке кабинетінде VK Object Storage үшін [аккаунт пен қол жеткізу кілтін жасаңыз](../../instructions/access-management/access-keys#s3-instructions-access-keys). Құпия қол жеткізу кілтін (**Secret Key**) сақтаңыз.
1. Қажетті құралдарды орнатыңыз:

   - [AWS CLI](../../../../tools-for-using-services/cli/aws-cli);
   - [s3cmd CLI](https://s3tools.org/download).

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>s3cmd CLI</tab>
</tablist>
<tabpanel>



1. Консольде команданы орындаңыз:

   ```console
   aws configure
   ```

1. VK Object Storage аккаунтын жасағанда алынған қол жеткізу кілтінің идентификаторын көрсетіңіз.
1. VK Object Storage аккаунтын жасағанда алынған **Secret Key** құпия қол жеткізу кілтін көрсетіңіз. Құпия кілт консольде көрсеткен кілт идентификаторына сәйкес болуы тиіс.
1. VK Object Storage сервисі орналасқан аймақты көрсетіңіз. Баптау аккаунттың [аймағына](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

   - `ru-msk` — Мәскеу аймағы;
   - `kz-ast` — Қазақстан аймағы.
   

1. Әдепкі шығу пішімін көрсетіңіз. Бұл баптау AWS CLI команданы орындау нәтижесін қандай түрде көрсететінін анықтайды. Қолжетімді нұсқалар:

   - `json` — деректер JSON пішімінде көрсетіледі, әдепкі мән;
   - `yaml` — деректер YAML пішімінде көрсетіледі;
   - `yaml-stream` — деректер ағынды режимде беріледі және YAML пішімінде қалыптастырылады;
   - `текст` — жолдық мәндер табуляциямен бөлінеді;
   - `таблица` — жолдық мәндер `|` белгісімен бөлінеді.

   AWS CLI бұл ақпаратты credentials-файлда `default` деп аталатын профильде (баптаулар жиынында) сақтайды. Профильді көрсетпей команда іске қосылғанда осы профилдегі ақпарат қолданылады.

</tabpanel>
<tabpanel>



1. Консольде команданы орындаңыз:

   ```console
   s3cmd --configure
   ```

1. VK Object Storage аккаунтын жасағанда алынған қол жеткізу кілтінің идентификаторын көрсетіңіз.
1. VK Object Storage аккаунтын жасағанда алынған **Secret Key** құпия қол жеткізу кілтін көрсетіңіз. Құпия кілт консольде көрсеткен кілт идентификаторына сәйкес болуы тиіс.
1. VK Object Storage сервисі орналасқан аймақты көрсетіңіз. Баптау аккаунттың [аймағына](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

   - `ru-msk` — Мәскеу аймағы;
   - `kz-ast` — Қазақстан аймағы.
   

1. **S3 Endpoint** — қосылу үшін хост атауын көрсетіңіз:

   - `hb.vkcloud-storage.ru` немесе `hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағы үшін;
   - `hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағы үшін.
   

1. Бакетке қол жеткізу үшін хост атауының үлгісін қосыңыз. **DNS-style bucket+hostname:port template for accessing a bucket** параметрінде мәнді көрсетіңіз:



   - `%(bucket)s.hb.vkcloud-storage.ru` немесе `%(bucket)s.hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағы үшін;
   - `%(bucket)s.hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағы үшін.

   

1. Қалған баптауларды әдепкі күйінде қалдырыңыз.
1. Баптаулар дұрыс енгізілсе, `Success. Your access key and secret key worked fine :-)` хабарламасы пайда болады. Баптауларды сақтаңыз.

   S3cmd CLI жиналған ақпаратты `~/.s3cfg` файлында сақтайды, оның мазмұнын қолмен өзгертуге болады.

</tabpanel>
</tabs>

## {var(s3}) қосылуын тексеру {params[number=1.2;position=prefix;anchor=s3-connect-cli-check]}

Бакеттер тізімін шығару үшін команданы орындаңыз:

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>s3cmd CLI</tab>
</tablist>
<tabpanel>



```console
aws s3 ls --endpoint-url <ENDPOINT_URL>
```

Мұнда:

- `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [аймағына](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

  - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағы үшін;
  - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағы үшін.
  

<warn>


Әдепкі бойынша AWS CLI Amazon серверлерімен жұмыс істеуге бапталған, сондықтан кез келген команданы орындағанда `--endpoint-url` параметрін міндетті түрде көрсетіңіз.

</warn>

</tabpanel>
<tabpanel>



```console
s3cmd ls
```

</tabpanel>
</tabs>

Консоль шығысында қолжетімді бакеттер тізімі көрсетілуі тиіс. Сақтағышта бірде-бір бакет жасалмаған болса, тізім бос болуы мүмкін.

Қосылу проблемалары туындаса, әзірлеуші құжаттамасына өтіңіз:

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-troubleshooting.html);
- [s3cmd CLI](https://s3tools.org/kb).

## Командалар мысалдары {params[number=1.3;position=prefix;anchor=s3-connect-cli-examples]}

Бакет жасау:

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>s3cmd CLI</tab>
</tablist>
<tabpanel>



```console
aws s3 mb s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
```

<details>
<summary>Команданы орындау нәтижесінің мысалы</summary>


```console
make_bucket: new-bucket-aws-cli
```
</details>

</tabpanel>
<tabpanel>



```console
s3cmd mb s3://<ИМЯ_БАКЕТА>
```

<details>
<summary>Команданы орындау нәтижесінің мысалы</summary>


```console
Bucket 's3://my-bucket/' created
```
</details>

</tabpanel>
</tabs>

Файлды бакетке жүктеу:

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>s3cmd CLI</tab>
</tablist>
<tabpanel>



```console
aws s3 cp <ПУТЬ_К_ЛОКАЛЬНОМУ_ФАЙЛУ> s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
```

<details>
<summary>Команданы орындау нәтижесінің мысалы</summary>


```console
upload: ..\Diagrams\example.svg to s3://new-bucket-aws-cli/example.svg
```
</details>

</tabpanel>
<tabpanel>



```console
s3cmd put <ПУТЬ_К_ЛОКАЛЬНОМУ_ФАЙЛУ> s3://<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА>
```

<details>
<summary>Команданы орындау нәтижесінің мысалы</summary>


```console
upload: 'local-file' -> 's3://my-bucket/new-object'
```
</details>

</tabpanel>
</tabs>

Объекттер тізімін алу:

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>s3cmd CLI</tab>
</tablist>
<tabpanel>



```console
aws s3 ls s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
```

<details>
<summary>Команданы орындау нәтижесінің мысалы</summary>


```console
                               PRE folder/
  2023-09-27 11:45:05     421326 picture-1.jpg
  2023-09-27 11:47:37       2713 picture-2.png
  2023-09-27 11:48:37       2662 picture-3.png
  2023-09-27 10:31:02      48314 picture-4.png
  2023-09-27 11:48:56        361 delete-picture.png
```
</details>

</tabpanel>
<tabpanel>



```console
s3cmd ls s3://<ИМЯ_БАКЕТА>
```

<details>
<summary>Команданы орындау нәтижесінің мысалы</summary>


```console
  2023-10-06 05:37      2713   s3://my-bucket/picture-1.png
  2023-10-06 05:36       361   s3://my-bucket/delete-picture.png
  2023-10-06 05:38     56849   s3://my-bucket/icon.ico
  2023-10-06 05:36     54970   s3://my-bucket/scheme.svg
  2023-10-05 06:58    110207   s3://my-bucket/scheme-picture.png
```
</details>

</tabpanel>
</tabs>