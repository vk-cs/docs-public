# Кіру саясаттары (bucket policy) {params[number=1;position=prefix;anchor=s3-concepts-bucket-policy]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

_Кіру саясаты (bucket policy)_ — [бакеттің](../../about#s3-concepts-about-bucket) мазмұны мен баптауларына кіруді басқару тәсілі. [Кіруді басқару тізімімен (ACL)](../s3-acl#s3-concepts-acl) салыстырғанда, кіру саясаты болжамды және икемді кіру моделін ұсынады.

Кіру саясаты мен ACL-ді бірлесіп қолдану `OwnershipControls` бакет параметрімен реттеледі, оның екі режимі бар:
- `BucketOwnerEnforced` — тек кіру саясаты қолданылады, ACL қолданылмайды (өшірілген). Құқықтарды бір жерде икемді басқарудың ұсынылатын тәсілі.
- `BucketOwnerPreferred` — алдымен саясат бойынша кіру тексеріледі, содан кейін ACL тексеріледі. Мысалы, кері үйлесімділікті сақтау жағдайында қолданылуы мүмкін. Әдепкі бойынша қосулы.

`BucketOwnerPreferred` режимін қолдану кіру саясаты мен ACL арасында қақтығыстар тудыруы мүмкін. Мүмкіндігінше бакет баптауларында ACL-ді [өшіру](../../../instructions/access-management/bucket-policy#s3-instructions-bucket-acl-enable-and-disable) ұсынылады, содан кейін `OwnershipControls` режимі `BucketOwnerEnforced` режиміне өзгертіледі.

Кіру саясатын қолдану мысалдары:

- бакет ішіндегі нысандарға кіруді басқару;
- бакетке сырттан оқу немесе жазу кіруін бақылау;
- жеке пайдаланушыларға немесе жобаларға кіру құқықтарын тағайындау;
- IP-адрестер, жол префикстері немесе басқа шарттар бойынша кіруді шектеу.

## Конфигурация {params[number=1.1;position=prefix;anchor=s3-concepts-bucket-policy-config]}

Кіру саясатының конфигурациясы бір немесе бірнеше ереже қамтитын JSON форматында беріледі.

JSON-файлының құрылымы:

```json
{
  "Version": "2012-10-17",
  "Id": "",
  "Statement": [
    {
      "Sid": "",
      "Action": [""],
      "Effect": "",
      "Principal": {
        "AWS":[""]
      },
      "Resource": [""],
      "Condition": {
        ...
      }
    },
  ...
  ]
}
```

Мұнда:

- `Id` — кіру саясатының бірегей идентификаторы (атауы).
- `Statement` — кіру саясатының ережелер массиві.
- `Sid` — ереженің бірегей идентификаторы (атауы).
- `Action` — ереже қолданылатын [әрекеттердің](#s3-concepts-bucket-policy-actions) жолы немесе жолдар массиві.
- `Effect` — әрекетті орындауға [рұқсат немесе тыйым](#s3-concepts-bucket-policy-effect).
- `Principal` — ереже қолданылатын [принципалдардың](#s3-concepts-bucket-policy-principal) (субъектілердің) жолы немесе жолдар массиві.
- `Condition` — ереженің қандай [шарттарда](#s3-concepts-bucket-policy-conditions) іске қосылатынын анықтайды.
- `Resource` — ереже орнатылатын [ресурс](#s3-concepts-bucket-policy-resources) көрсетілген `arn:aws:s3:::<РЕСУРС>` форматындағы жол немесе жолдар массиві.

`Action`, `Effect`, `Principal`, `Condition` және `Resource` параметрлерінің толық сипаттамалары төменде берілген.

## Әрекеттер {params[number=1.2;position=prefix;anchor=s3-concepts-bucket-policy-actions]}

`Action` параметрі бакеттер мен нысандармен қандай әрекеттердің [рұқсат етілетінін немесе тыйым салынатынын](#s3-concepts-bucket-policy-effect) анықтайды.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:AbortMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құрамдас жүктеуді тоқтатып, жүктелген бөліктерді өшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListMultipartUploadParts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құрамдас жүктеудің бөліктерін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListBucketMultipartUploadParts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі аяқталмаған құрамдас жүктеулер тізімін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның мазмұнын сұрау (жүктеп алу)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectVersion`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның нақты нұсқасының мазмұнын сұрау (жүктеп алу)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectAttributes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның кеңейтілген атрибуттарын сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectVersionAttributes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның нақты нұсқасының кеңейтілген атрибуттарын сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанды жүктеу немесе қайта жазу (версиялау қосылғанда — жаңа нұсқа жасау)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанды өшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteObjectVersion`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның нақты нұсқасын өшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның ACL-ін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectVersionAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның нақты нұсқасының ACL-ін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның ACL-ін орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectVersionAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның нақты нұсқасының ACL-ін орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысан тегтерін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысан тегтерін орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысан тегтерін өшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның мерзімсіз құлыптау күйін тексеру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның мерзімсіз құлыптауын орнату немесе алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның уақытша құлыптау күйін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның уақытша құлыптауын орнату немесе өзгерту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:BypassGovernanceRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уақытша құлыптауды айналып өту</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі нысандар тізімін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListBucketVersions`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысандар нұсқаларының және өшіру маркерлерінің тізімін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің ACL-ін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің ACL-ін орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің кіру саясатын сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің кіру саясатын орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің кіру саясатын өшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketPolicyStatus`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Публичтік кіруді көрсететін бакет күйін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі кіруді басқару конфигурациясын сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі кіруді басқару конфигурациясын орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет деңгейіндегі нысандарды құлыптау конфигурациясын сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакет деңгейіндегі нысандарды құлыптау конфигурациясын орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің CORS-конфигурациясын сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің CORS-конфигурациясын орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің статикалық веб-сайт конфигурациясын сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің статикалық веб-сайт конфигурациясын орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттен статикалық веб-сайт конфигурациясын өшіру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Хабарландырулар конфигурациясын сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Хабарландырулар конфигурациясын орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketVersioning`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің версиялау күйін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketVersioning`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің версиялауын қосу немесе уақытша тоқтату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetEncryptionConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі шифрлау конфигурациясын сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutEncryptionConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттегі шифрлау конфигурациясын орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік цикл ережелерін сұрау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өмірлік цикл ережелерін орнату немесе қайта жазу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketLocation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакеттің өңірін алу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бакетті өшіру</p></td>
</tr>
</tbody>
</table>

## Рұқсат және тыйым {params[number=1.3;position=prefix;anchor=s3-concepts-bucket-policy-effect]}

[Әрекеттерге](#s3-concepts-bucket-policy-actions) рұқсат (`Allow`) немесе тыйым (`Deny`) жасырын (implicit) және ашық (explicit) түрде қолданылуы мүмкін.
- Жасырын рұқсат (implicit allow): VK Object Storage автоматты түрде орнатылады және барлық ішкі [принципалдарға](#s3-concepts-bucket-policy-principal) әдепкі түрде қолданылады.
- Жасырын тыйым (implicit deny): VK Object Storage автоматты түрде орнатылады және барлық сыртқы [принципалдарға](#s3-concepts-bucket-policy-principal) әдепкі түрде қолданылады.
- Ашық рұқсат (explicit allow): [қолданушы](../../../instructions/access-management/bucket-policy#s3-instructions-bucket-policy) қол жетімділік саясаттары арқылы `Effect` параметрі арқылы орнатылады:

    ```json
    ...
    "Effect": "Allow"
    ...
    ```

- Ашық тыйым (explicit deny): [қолданушы](../../../instructions/access-management/bucket-policy#s3-instructions-bucket-policy) қол жетімділік саясаттары арқылы `Effect` параметрі арқылы орнатылады:

    ```json
    ...
    "Effect": "Deny"
    ...
    ```

Сәйкесінше:

- ішкі принципалдарға әдепкі бойынша барлық әрекеттер рұқсат етіледі (implicit allow), ал кіру айқын тыйымдармен (explicit deny) шектеледі.
- сыртқы принципалдарға: әдепкі бойынша барлық әрекеттерге тыйым салынады (implicit deny), ал кіру айқын рұқсаттардың (explicit allow) есебінен кеңейтіледі.

## Принципалдар {params[number=1.4;position=prefix;anchor=s3-concepts-bucket-policy-principal]}

  <info>

  

  VK Object Storage [Canonical User ID](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-federated-web-identity) бойынша принципалды идентификациялауды, сондай-ақ [федерация](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-federated-web-identity) құрамындағы принципалды қолдамайды.

  

  </info>

`Principal` параметрі әрекеттердің дәл кімге рұқсат етілетінін немесе тыйым салынатынын анықтайды. Принципалдардың бірнеше нұсқасы қолдау көрсетіледі.

- Аутентификациясыз публичтік кіру (анонимді). Мысалы, статикалық сайттарды жариялау үшін.

  <warn>

  
  Қажеттілік болмаса, аутентификациясыз анонимді кіруді [рұқсат ету](#s3-concepts-bucket-policy-effect) ұсынылмайды. Ашық жариялау белгілі бір қауіптермен байланысты: деректерді жоғалту, сақтауышқа жағымсыз жүктеулер, конфигурацияны жоспарланбаған өзгерту.
  

  </warn>

  ```json
  ...
  "Principal": "*"
  ...
  ```

- Жоба бойынша кіру — саясат VK Cloud жобасының пайдаланушыларына және сервистік есеп жазбаларына қолданылады.

  ```json
  ...
  "Principal": {
      "AWS": "<ID_ПРОЕКТА>"
  }
  ...
  ```

  Мұнда `<ID_ПРОЕКТА>` — саясат қолданылатын жобаның идентификаторы. Ол өзіндік жобаны да, VK Cloud басқа жобаны да көрсете алады.

- VK Object Storage белгілі бір аккаунтына кіруді беру.

  ```json
  ...
  "Principal": {
      "AWS": "arn:aws:iam::<ID_ПРОЕКТА>:user/<АККАУНТ_S3>"
  }
  ...
  ```

  Мұнда:

    - `<ID_ПРОЕКТА>` — саясат қолданылатын жобаның идентификаторы. Ол өзіндік жобаны да, VK Cloud басқа жобаны да көрсете алады.
    - `<АККАУНТ_S3>` — VK Object Storage аккаунтының атауы.

- Сервистік есеп жазбасы арқылы қосымшаларға немесе сервистерге кіру.

  ```json
  ...
  "Principal": {
      "AWS": "arn:aws:iam::<ID_ПРОЕКТА>:user/serviceusers-<СЕРВИСНЫЙ_ПОЛЬЗОВАТЕЛЬ>"
  }
  ...
  ```

  Мұнда:

    - `<ID_ПРОЕКТА>` — саясат қолданылатын жобаның идентификаторы. Ол өзіндік жобаны да, VK Cloud басқа жобаны да көрсете алады.
    - `<СЕРВИСНЫЙ_ПОЛЬЗОВАТЕЛЬ>` — VK Object Storage үшін арналған VK Cloud сервистік пайдаланушының атауы.

- VK Object Storage префикстік кілті:

  ```json
  ...
  "Principal": {
      "AWS": "arn:aws:iam::<ID_ПРОЕКТА>:user/<ПРЕФИКСНЫЙ_КЛЮЧ>"
  }
  ...
  ```

  Мұнда:

    - `<ID_ПРОЕКТА>` — саясат қолданылатын жобаның идентификаторы. Жобадағы бакеттердің біріне байланған тек префикстік кілттер қолдау көрсетіледі.
    - `<ПРЕФИКСНЫЙ_КЛЮЧ>` — VK Object Storage префикстік кілтінің атауы.

## Шарттар {params[number=1.5;position=prefix;anchor=s3-concepts-bucket-policy-conditions]}

`Condition` параметрі ереженің қандай шарттарда іске қосылатынын анықтайды. Екі параметр көмегімен беріледі: [оператор](#s3-concepts-bucket-policy-conditions-operator) және [кілт](#s3-concepts-bucket-policy-conditions-keys).

### Операторлар {params[number=1.5.1;position=prefix;anchor=s3-concepts-bucket-policy-conditions-operator]}

`Condition` блогының ішінде көрсетіледі және мәндердің тексерудің қалай өтетінін анықтайды.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`StringEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шарт кілтінің жолдық мәнінің көрсетілген мәнге (немесе тізімдегі мәндердің біріне) қатаң сәйкестігін тексеру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`StringNotEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шарт кілтінің жолдық мәнінің көрсетілген мәнге сәйкес келмеуін (немесе тізімдегі ешбір мәнге сәйкес келмеуін) тексеру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NumericEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шарт кілтінің сандық мәнінің көрсетілген санға (немесе тізімдегі сандардың біріне) қатаң сәйкестігін тексеру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NumericLessThan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шарт кілтінің сандық мәні көрсетілген саннан кіші болса — ақиқат</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DateEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Күні мен уақытының мәні [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) форматындағы көрсетілген мәнге тең болса — ақиқат</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IpAddress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұраныс көзінің IP-адресі көрсетілген IPv4 немесе IPv6 CIDR-диапазонына кірсе — ақиқат</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NotIpAddress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұраныс көзінің IP-адресі көрсетілген IPv4 немесе IPv6 CIDR-диапазонына кірмесе — ақиқат</p></td>
</tr>
</tbody>
</table>

### Кілттер {params[number=1.5.2;position=prefix;anchor=s3-concepts-bucket-policy-conditions-keys]}

[Оператордың](#s3-concepts-bucket-policy-conditions-operator) ішінде кілт/мән форматында көрсетіледі.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 36.3636%;">
<col style="width: 63.6364%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-legal-hold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның мерзімсіз құлыптау күйі. Мерзімсіз құлыптау қосулы болуына байланысты операцияларды рұқсат етеді немесе тыйым салады. Мүмкін мәндер: `ON`, `OFF`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-mode`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның уақытша құлыптау режимі. Ұстау режиміне байланысты операцияларды бақылау үшін қолданылады. Мүмкін мәндер: `GOVERNANCE`, `COMPLIANCE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-remaining-retention-days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысанның уақытша құлыптауы аяқталғанға дейінгі қалған күндер саны. Құлыптаудың қалған күндер санына байланысты операцияларды бақылау үшін қолданылады. 0 және одан үлкен сандық мәндер қолдау көрсетіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-retain-until-date`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нысан ұсталатын күн мен уақыт, [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) форматында. Құлыптау аяқталу күніне байланысты операцияларды бақылау үшін қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aws:SourceIp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұраныс келген клиенттің IP-адресі. IPv4 немесе IPv6 CIDR-диапазондары бойынша кіруді шектеу үшін қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:x-amz-server-side-encryption`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шифрлау алгоритмі. [SSE-S3](../../encryption#s3-concepts-encryption-process-sse-s3) шифрлауынсыз қоймаға жүктеуді шектеу үшін қолданылады. Мүмкін мән: `AES256`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:x-amz-server-side-encryption-customer-algorithm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шифрлау алгоритмі. [SSE-C](../../encryption#s3-concepts-encryption-process-sse-c) шифрлауынсыз қоймаға жүктеуді шектеу үшін қолданылады. Мүмкін мән: `AES256`</p></td>
</tr>
</tbody>
</table>

## Ресурстар {params[number=1.6;position=prefix;anchor=s3-concepts-bucket-policy-resources]}

`Resource` параметрі мыналарды қамтуы мүмкін:
- бакетке көрсететін жол:

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>"
  ```

- нысанға көрсететін жол:

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА>"
  ```

- `*` (wildcard) маскасы бар, нысан кілтінің белгілі бір префиксі бар нысандарға көрсететін жол:

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>/<ЧАСТЬ_КЛЮЧА_ОБЪЕКТА>/*"
  ```

  немесе

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>/<ЧАСТЬ_КЛЮЧА_ОБЪЕКТА>*"
  ```

- `*` (wildcard) маскасы бар, нысан кілтінің белгілі бір суффиксі бар нысандарға көрсететін жол:

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>/*<ЧАСТЬ_КЛЮЧА_ОБЪЕКТА>"
  ```

- бірнеше ресурсы бар жолдар массиві:

  ```json
  "Resource": [
    "arn:aws:s3:::<ИМЯ_БАКЕТА>",
    "arn:aws:s3:::<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА>"
  ]
  ```

  Бұл жағдайда бакеттерге арналған әрекеттер тек бакеттерге қолданылады, ал нысандарға арналған әрекеттер — тек нысандарға қолданылады.

## Конфигурация мысалдары {params[number=1.7;position=prefix;anchor=s3-concepts-bucket-policy-examples]}

- Объекттерді тек көрсетілген IP-адрестер диапазонынан анонимді пайдаланушыларға (сыртқы [принципалдарға](#s3-concepts-bucket-policy-effect)) жүктеп алуға рұқсат беру:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowGetOnlyFromCIDR",
        "Effect": "Allow",
        "Principal": "*",
        "Action": "s3:GetObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "IpAddress": {
            "aws:SourceIp": ["203.0.113.0/24", "198.51.100.0/24"]
          }
        }
      }
    ]
  }
  ```

- Объекттерді көрсетілген IP-адрестен жүктеп алуды белгілі бір пайдаланушыға (ішкі [принципалға](#s3-concepts-bucket-policy-effect)) тыйым салу:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyGetFromSingleIP",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-b"
        },
        "Action": "s3:GetObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "IpAddress": {
            "aws:SourceIp": "198.51.100.10/32"
          }
        }
      }
    ]
  }
  ```

- Кейбір пайдаланушыларға (басқа `mcs9876543210` жобасының сыртқы [принципалдарына](#s3-concepts-bucket-policy-effect)) белгілі бір префиксті объекттерге толық қолжетімділік беру:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "UserAFullAccessToFolderA",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-a"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectAttributes",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:GetObjectTagging",
          "s3:PutObjectTagging",
          "s3:DeleteObjectTagging",
          "s3:GetObjectAcl",
          "s3:PutObjectAcl",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/folder-a/*"]
      },
      {
        "Sid": "UserBFullAccessToFolderB",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-b"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectAttributes",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:GetObjectTagging",
          "s3:PutObjectTagging",
          "s3:DeleteObjectTagging",
          "s3:GetObjectAcl",
          "s3:PutObjectAcl",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/folder-b/*"]
      }
    ]
  }
  ```

- Пайдаланушыларға немесе сервистік аккаунттарға (басқа `mcs9876543210` жобасының сыртқы [принципалдарына](#s3-concepts-bucket-policy-effect)) белгілі бір префиксті объекттерге толық қолжетімділік беру:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ProjectFullAccessToSharedFolder",
        "Effect": "Allow",
        "Principal": {
          "AWS": "mcs9876543210"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectAttributes",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:GetObjectTagging",
          "s3:PutObjectTagging",
          "s3:DeleteObjectTagging",
          "s3:GetObjectAcl",
          "s3:PutObjectAcl",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/shared/*"]
      }
    ]
  }
  ```

- Пайдаланушыларға немесе сервистік аккаунттарға (басқа `mcs9876543210` жобасының сыртқы [принципалдарына](#s3-concepts-bucket-policy-effect)) объекттерді тек белгілі бір IP-адрестерден жазуға рұқсат беру:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowPutOnlyFromCIDR",
        "Effect": "Allow",
        "Principal": {
          "AWS": "mcs9876543210"
        },
        "Action": "s3:PutObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "IpAddress": {
            "aws:SourceIp": ["203.0.113.0/24"]
          }
        }
      }
    ]
  }
  ```

- Кез келген объектті жүктеп алуды және осы тыйымды айналып өтуді белгілі бір пайдаланушыға (ішкі [принципалға](#s3-concepts-bucket-policy-effect)) тыйым салу:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyDownloadObjectAndVersions",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-b"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectVersion"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"]
      },

      {
        "Sid": "DenyBypassPrevention",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-b"
        },
        "Action": [
          "s3:PutBucketPolicy",
          "s3:DeleteBucketPolicy"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      }
    ]
  }
  ```

- Кез келген объектті жоюды және осы тыйымды айналып өтуді белгілі бір пайдаланушыға (ішкі [принципалға](#s3-concepts-bucket-policy-effect)) тыйым салу:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyDeleteObjectAndVersions",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:DeleteObject",
          "s3:DeleteObjectVersion"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"]
      },

      {
        "Sid": "DenyBypassPreventionObject",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutObject"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"]
      },

      {
        "Sid": "DenyBypassPreventionBucket",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutLifecycleConfiguration",
          "s3:PutBucketPolicy",
          "s3:DeleteBucketPolicy",
          "s3:PutBucketVersioning" 
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      }
    ]
  }
  ```

- Объекттерді блоктау мерзімін орнатуға немесе өзгертуге белгілі бір пайдаланушыға (басқа `mcs9876543210` жобасының сыртқы [принципалына](#s3-concepts-bucket-policy-effect)) рұқсат беру, егер сұралған мерзім 10 күннен аспаса:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowShortRetention",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-a"
        },
        "Action": [
          "s3:PutObjectRetention"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "NumericLessThan": {
            "s3:object-lock-remaining-retention-days": 11
          }
        }
      }
    ]
  }
  ```

- Бакетке қолжетімділікті пайдаланушыға (ішкі [принципалға](#s3-concepts-bucket-policy-effect)) толықтай тыйым салу:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ExplicitDenyInternalUser",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": "s3:*",
        "Resource": [
          "arn:aws:s3:::my-bucket",
          "arn:aws:s3:::my-bucket/*"
        ]
      }
    ]
  }
  ```

- Пайдаланушыға (басқа `mcs9876543210` жобасының сыртқы [принципалына](#s3-concepts-bucket-policy-effect)) тек өзінің бакетінің нұсқалар тізімін (тарихын) көруге рұқсат беру:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowExternalUserListBucket",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-a"
        },
        "Action": [
          "s3:ListBucket",
          "s3:ListBucketVersions",
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      }
    ]
  }
  ```

- Белгілі бір бакет, объект, префикс үшін ережелер жинағын сыртқы және ішкі [принципалдарға](#s3-concepts-bucket-policy-effect) орнату:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "Разрешить list-object анонимным пользователям",
        "Effect": "Allow",
        "Principal": "*",
        "Action": "s3:ListBucket",
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Запретить просмотр, редактирование, удаление объекта my-object-1 внутреннему пользователю user-internal-a",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectVersion",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:DeleteObjectVersion"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/my-object-1"]
      },
      {
        "Sid": "Запретить изменение правил жизненного цикла бакета и его объектов внутреннему пользователю user-internal-a",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutLifecycleConfiguration"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Запретить изменение и удаление политики бакета my-bucket внутреннему пользователю user-internal-a",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutBucketPolicy",
          "s3:DeleteBucketPolicy"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Разрешить list-bucket для get-object объектов только с префиксом 'directory' внешним пользователям из другого проекта mcs9876543210",
        "Effect": "Allow",
        "Principal": {
            "AWS": "mcs9876543210"
        },
        "Action": [
          "s3:ListBucket"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Разрешить get-object объектов только с префиксом 'directory' внешним пользователям из другого проекта mcs9876543210",
        "Effect": "Allow",
        "Principal": {
            "AWS": "mcs9876543210"
        },
        "Action": [
          "s3:GetObject"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/directory/*"]
      }     
    ]
  }
  ```

- Мерзімсіз объекттерді блоктауды өзгертуді белгілі бір пайдаланушыға (ішкі [принципалға](#s3-concepts-bucket-policy-effect)) тыйым салу, егер ол қосылған болса:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyPutLegalHold",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutObjectLegalHold"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "StringEquals": {
            "s3:object-lock-legal-hold": "ON"
          }
        }
      }
    ]
  }
  ```

- Уақытша объекттерді блоктауды өзгертуді, онда `GOVERNANCE` режимі орнатылған, белгілі бір пайдаланушыға (ішкі [принципалға](#s3-concepts-bucket-policy-effect)) тыйым салу:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyPutObjectRetention",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutObjectRetention",
          "s3:BypassGovernanceRetention"
        ],
        "Resource": ["arn:aws:s3:::test-bucket-1/*"],
        "Condition": {
          "StringEquals": {
            "s3:object-lock-mode": "COMPLIANCE"
          }
        }
      }
    ]
  }
  ```

- Объекттерді сақтау мерзімін орнатуға пайдаланушыларға (басқа `mcs9876543210` жобасының сыртқы [принципалдарына](#s3-concepts-bucket-policy-effect)) рұқсат беру, егер сұралған күн `2026-09-17` болса:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ExplicitAllowForExternalPrincipals",
        "Effect": "Allow",
        "Principal": {
          "AWS": "mcs9876543210" 
        },
        "Action": [
          "s3:PutObjectRetention",
          "s3:BypassGovernanceRetention"
        ],
        "Resource": ["arn:aws:s3:::test-bucket-1/*"],
        "Condition": {
          "DateEquals": {
            "s3:object-lock-retain-until-date": "2026-09-17T00:00:00Z"
          }
        }
      }
    ]
  }
  ```

- Объектілерді SSE-S3 шифрлауынсыз жүктеуге тыйым салу:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyUnencryptedUploads",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:PutObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "StringNotEquals": {
            "s3:x-amz-server-side-encryption": "AES256"
          }
        }
      }
    ]
  }
  ```

- Объектілерді SSE-C шифрлауынсыз жүктеуге тыйым салу:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyUploadsWithoutSSEC",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:PutObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "StringNotEquals": {
            "s3:x-amz-server-side-encryption-customer-algorithm": "AES256"
          }
        }
      }
    ]
  }
  ```
