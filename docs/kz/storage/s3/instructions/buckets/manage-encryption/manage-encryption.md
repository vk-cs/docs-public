# Бакет шифрлауын басқару {params[number=1;position=prefix;anchor=s3-instructions-manage-encryption]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бакет үшін әдепкі [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) шифрлауын қосуға болады. Қосылғаннан кейін бакетке жүктелген немесе көшірілген әрбір объект үшін SSE-S3 шифрлауының берілген параметрлері қолданылады. Бұл бакетке бұрын қосылған объектілер үшін шифрлау қолданылмайды.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).

1. Қажетті бакет орналасқан [жобаны таңдаңыз](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакеттің баптауларына келесі тәсілдердің бірімен өтіңіз:

   - Қажетті бакет үшін ![ ](../../../assets/more-icon.svg "inline") түймесін басып, **Баптаулар** тармағын таңдаңыз.
   - Қажетті бакеттің атын басып, бакет бетінде **Бакет баптаулары** түймесін басыңыз.

1. **Шифрлау** қойындысына өтіңіз.
1. Ауыстырып қосқыштың көмегімен шифрлауды қосыңыз немесе өшіріңіз. Әрекетке байланысты келесі нәтижелердің бірі болады:

   - Шифрлау қосылған кезде жаңа объектілер шифрлаумен жүктеледі, ал бұрын шифрланбаған объектілер шифрланбай қалады.
   - Шифрлау өшірілген кезде жаңа объектілер шифрлаусыз жүктеледі, ал бұрын шифрланған объектілер шифрланған күйде қалады.

1. **Сақтау** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консольді ашып, бакеттің әдепкі шифрлауымен қажетті әрекетті орындаңыз:

   <tabs>
   <tablist>
   <tab>Күйді білу</tab>
   <tab>Қосу</tab>
   <tab>Өшіру</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   aws s3api get-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — шифрлау баптауларын көру қажет бакеттің аты.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   <details>
   <summary>Шифрлау баптауларын көру командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3api get-bucket-encryption \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```console
   {
      "ServerSideEncryptionConfiguration": {
         "Rules": [
            {
               "ApplyServerSideEncryptionByDefault": {
                  "SSEAlgorithm": "AES256"
               }
            }
         ]
      }
   }
   ```

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Шифрлау қосылған кезде жаңа объектілер шифрлаумен жүктеледі, ал бұрын шифрланбаған объектілер шифрланбай қалады.

   ```console
   aws s3api put-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — шифрлауды қосу қажет бакеттің аты.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   <details>
   <summary>Шифрлауды қосу командасының мысалы</summary>


   ```console
   aws s3api put-bucket-encryption \
      --bucket my-bucket \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Шифрлау өшірілген кезде жаңа объектілер шифрлаусыз жүктеледі, ал бұрын шифрланған объектілер шифрланған күйде қалады.

   ```console
   aws s3api delete-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — шифрлауды өшіру қажет бакеттің аты.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   <details>
   <summary>Шифрлауды өшіру командасының мысалы</summary>


   ```console
   aws s3api delete-bucket-encryption \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>
