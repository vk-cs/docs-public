# Сақтау сыныптары {params[number=1;position=prefix;anchor=s3-instructions-change-storage-class]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage мына нысандар үшін [сақтау сыныптарын](../../concepts/about#s3-concepts-about-storage-class) өзгертуге қолдау көрсетеді:

- бакет,
- объект,
- құрама жүктеу.


<err>


Сақтау сыныбын өзгерген кезде [тарифтеленетін](../../tariffication) трафик беріледі.

</err>

## Бакеттің сақтау сыныбын өзгерту {params[number=1.1;position=prefix;anchor=s3-instructions-change-storage-class-bucket]}

<warn>


Бакеттің сақтау сыныбын өзгергенде оның құрамындағы нысандардың сақтау сыныбы өзгеріссіз қалады. Жаңа сынып жаңадан қосылатын нысандарға қолданылады.

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакеттің баптауларына мына тәсілдердің бірімен өтіңіз:

   - Қажетті бакет үшін ![ ](../../assets/more-icon.svg "inline") басып, **Баптаулар** тармағын таңдаңыз.
   - Қажетті бакеттің атауын басып, бакет бетінде **Бакет баптаулары** түймесін басыңыз.

1. **Сақтау сыныбы** қойындысына өтіңіз.
1. Қажетті сыныпты белгілеп, **Өзгерістерді сақтау** түймесін басыңыз.

   Енді осы бакетке қосатын жаңа нысандар сәйкес сақтау сыныбына ие болады. Бұрын қосылған нысандардың сақтау сыныбы өзгермейді.

   Әр нысанның сақтау сыныбын бакет нысандары тізіміндегі **Сақтау сыныбы** бағанынан [қарауға](../objects/manage-object#s3-instructions-manage-object-list) болады.

</tabpanel>
</tabs>

## Объекттің сақтау сыныбын өзгерту {params[number=1.2;position=prefix;anchor=s3-instructions-change-storage-class-object]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. [AWS CLI](../../connect/s3-cli#s3-connect-cli) орнатылып, бапалмаған болса, орнатыңыз және бапаңыз.
1. Консольде команданы орындаңыз:

   - бакеттегі бір объект үшін:

     ```console
     aws s3 cp s3://<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА> s3://<ИМЯ_БАКЕТА>/ --storage-class <КЛАСС_ХРАНЕНИЯ> --endpoint-url <ENDPOINT_URL>
     ```

   - бакеттегі барлық объект үшін:

     ```console
     aws s3 cp s3://<ИМЯ_БАКЕТА>/ s3://<ИМЯ_БАКЕТА>/ --recursive --storage-class <КЛАСС_ХРАНЕНИЯ> --endpoint-url <ENDPOINT_URL>
     ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қажетті объект немесе объектілер орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — жолын қоса алғанда, объекттің толық атауы.
   - `<КЛАСС_ХРАНЕНИЯ>` — объектілерге тағылатын сақтау сыныбы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Москва өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

</tabpanel>
</tabs>

## Құрама жүктеудің сақтау сыныбын өзгерту {params[number=1.3;position=prefix;anchor=s3-instructions-change-storage-class-multipart-upload]}

Сақтау сыныбы құрама жүктеуді (InitiateMultipart және CompleteMultipart операцияларын) инициациялау немесе аяқтау кезінде тағылады. Сынып көрсетілмесе, бакеттің сақтау сыныбы тағылады.

Құрама жүктеу арқылы бакетке орналастырылған объекттің сақтау сыныбын өзгерту үшін:

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. [AWS CLI](../../connect/s3-cli#s3-connect-cli) орнатылып, бапалмаған болса, орнатыңыз және бапаңыз.
1. Құрама жүктеудің аяқталуын күтіңіз.
1. Консольде команданы орындаңыз:

   - бакеттегі бір объект үшін:

     ```console
     aws s3 cp s3://<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА> s3://<ИМЯ_БАКЕТА>/ --storage-class <КЛАСС_ХРАНЕНИЯ> --endpoint-url <ENDPOINT_URL>
     ```

   - бакеттегі барлық объект үшін:

     ```console
     aws s3 cp s3://<ИМЯ_БАКЕТА>/ s3://<ИМЯ_БАКЕТА>/ --recursive --storage-class <КЛАСС_ХРАНЕНИЯ> --endpoint-url <ENDPOINT_URL>
     ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қажетті объект немесе объектілер орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — жолын қоса алғанда, объекттің толық атауы.
   - `<КЛАСС_ХРАНЕНИЯ>` — объектілерге тағылатын сақтау сыныбы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Москва өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

</tabpanel>
</tabs>