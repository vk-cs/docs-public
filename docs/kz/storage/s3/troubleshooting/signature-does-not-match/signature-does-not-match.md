# Объекттік қоймадағы SignatureDoesNotMatch қатесі {params[number=1;position=prefix;anchor=s3-signature-does-not-match]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Объекттік қоймаға API арқылы немесе AWS CLI көмегімен қол жеткізген кезде келесі қате қайтарылады:

```console
An error occurred (SignatureDoesNotMatch) when calling the... 
operation: The request signature we calculated does not match the signature you provided. 
Check your key and signing method`.
```

Бұл қате сұраныстың қолтаңбасы (signature) сервер күтетін қолтаңбаға сәйкес келмейтінін көрсетеді. Себебі әдетте клиенттік ортаның конфигурациясымен байланысты.

### Шешу {params[anchor=s3-signature-does-not-match-resolve]}

1. Команданың `--endpoint-url` параметрінде сервис домені дұрыс көрсетілгенін және аккаунттың [аймағына](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) VK Object Storage сәйкес келетінін тексеріңіз:

   - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағының домені;
   - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағының домені.

1. **Access Key ID** және **Secret Access Key** мәндері `~/.aws/credentials` конфигурациялық файлында қате жазу, артық бос орындар немесе басқа таңбалар болмай енгізілгенін тексеріңіз. Сондай-ақ, орта айнымалылары (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) конфигурациялық файлдағы мәндерді қайта анықтамайтынын тексеріңіз.

   Рұқсат кілттеріндегі қатені болдырмау үшін [аккаунтыңызға](../../instructions/access-management/access-keys#s3-instructions-access-keys) VK Object Storage жаңа **Access Key ID** және **Secret Access Key** жұбын жасаңыз.

1. Жүйелік уақыт дәл уақыт серверімен (NTP) синхрондалғанын тексеріңіз.

   <info>

   
   Жүйелік уақыт серверлік уақыттан 15 минуттан астам өзгеше болса, қолтаңба жарамсыз болып есептеледі.
   

   </info>

   Уақытты мәжбүрлеп синхрондау үшін команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo timedatectl set-ntp true
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   w32tm /resync
   ```

   
   
   </tabpanel>
   </tabs>

1. Сұраныстың қалыптасуы туралы толық ақпарат алу және қатенің себебін анықтау үшін AWS CLI командасына `--debug` жалаушасын қосыңыз.


1. Егер проблема сақталса, [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініңіз.