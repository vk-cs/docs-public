# NoSuchBucket қатесі {params[number=1;position=prefix;anchor=cdn-no-bucket]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

CDN қызметін VK Object Storage бакеті контент көзі ретінде пайдаланғанда, пайдаланушы сұралған контенттің орнына қате туралы хабарламасы бар XML файлын алады:

```xml
<Error>
  <Code>NoSuchBucket</Code>
  <Message>The specified bucket does not exist</Message>
  <RequestId>VHT...jh1c</RequestId>
</Error>
```

Мәселе CDN ресурстарының баптауларында Host тақырыбының `Пересылать` параметрі қолданылатындықтан туындайды. Бұл баптау тақырып мәні ретінде алғашқы бапталған дербес доменнің атауын қайтарады және бакетті іздеу осы мән бойынша жүргізіледі.

### Шешім {params[anchor=cdn-no-bucket-solving]}

Host тақырыбын `<ИМЯ_БАКЕТА>.<ДОМЕН_СЕРВИСА>` форматында [орнатыңыз](../../../../networks/cdn/instructions/manage-cdn/origin-settings#cdn-origin-settings-host-header).

Мұнда:

- `<ИМЯ_БАКЕТА>` — қажетті контентті қамтитын VK Object Storage бакетінің атауы.
- `<ДОМЕН_СЕРВИСА>` — VK Object Storage сервисінің домені, ол аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес келуі керек:

    - `hb.vkcloud-storage.ru` немесе `hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
    - `hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
