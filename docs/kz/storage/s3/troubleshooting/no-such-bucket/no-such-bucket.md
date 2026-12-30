# Бакетпен AWS CLI арқылы жұмыс істегенде NoSuchBucket қатесі пайда болады {params[number=1;position=prefix;anchor=s3-no-such-bucket]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бар болатын бакет үшін AWS CLI-де команда орындағанда `An error occurred (NoSuchBucket) when calling the... operation: The specified bucket does not exist` қатесі қайтарылады.

Мәселе бірнеше себептермен пайда болуы мүмкін:

- бакет атауындағы қателер;
- AWS CLI конфигурациясындағы регион аккаунттың [регионына](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)  сәйкес келмейді;
- VK Object Storage сервисінің домені команда көрсетілмеген немесе дұрыс көрсетілмеген.

### Шешу {params[anchor=s3-no-such-bucket-resolve]}

1. Бакет атауы дұрыс көрсетілгенін тексеріңіз.
1. Команданың `--endpoint-url` параметрінде сервис домені дұрыс көрсетілгені және VK Object Storage аккаунтының [регионына](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес келетінін тексеріңіз:

   - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу регионасының домені;
   - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан регионасының домені.
   
1. AWS CLI конфигурациясын тексеріңіз:

   ```console
   aws configure list
   ```
   Жауапта `region` өрісінде VK Object Storage аккаунтының [регионына](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес келетін мәндердің бірі болуы керек:

   - `ru-msk` — Мәскеу регионасы үшін;
   - `kz-ast` — Қазақстан регионасы үшін.
   


1. Егер `region` өрісінің мәні дұрыс болмаса, AWS CLI баптауларын өзгертіңіз:

   1. Команданы орындаңыз:

      ```console
      aws configure
      ```

   1. Параметрлердің мәндерін толтырыңыз:

      - `AWS Access Key ID`: сіздің [VK Object Storage аккаунтыңыз](../../instructions/access-management/access-keys#s3-instructions-access-keys) үшін **Access Key ID** мәнін енгізіңіз.
      - `AWS Secret Access Key`: сіздің [VK Object Storage аккаунтыңыз](../../instructions/access-management/access-keys#s3-instructions-access-keys) үшін **Secret Key** мәнін енгізіңіз.
      - `Default region name`: `ru-msk` немесе `kz-ast`.
      - `Default output format`: `json` енгізіңіз.