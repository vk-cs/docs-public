# {heading(Бакет шифрлауын басқару)[id=s3-instructions-manage-encryption]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

Бакет үшін әдепкі {linkto(../../../concepts/encryption#s3-concepts-encryption-process-sse-s3)[text=SSE-S3]} шифрлауын қосуға болады. Қосылғаннан кейін бакетке жүктелген немесе көшірілген әрбір объект үшін SSE-S3 шифрлауының берілген параметрлері қолданылады. Бұл бакетке бұрын қосылған объектілер үшін шифрлау қолданылмайды.

{tabs}

{tab(Жеке кабинет{ifdef(s3,s3-pdf)} IAM Only{/ifdef})}

1. {var(cloud)} жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).

1. Қажетті бакет орналасқан {linkto(../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select)[text=жобаны таңдаңыз]}.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакеттің баптауларына келесі тәсілдердің бірімен өтіңіз:

   - Қажетті бакет үшін ![ ](../../../assets/more-icon.svg "inline") түймесін басып, **Баптаулар** тармағын таңдаңыз.
   - Қажетті бакеттің атын басып, бакет бетінде **Бакет баптаулары** түймесін басыңыз.

1. **Шифрлау** қойындысына өтіңіз.
1. Ауыстырып қосқыштың көмегімен шифрлауды қосыңыз немесе өшіріңіз. Әрекетке байланысты келесі нәтижелердің бірі болады:

   - Шифрлау қосылған кезде жаңа объектілер шифрлаумен жүктеледі, ал бұрын шифрланбаған объектілер шифрланбай қалады.
   - Шифрлау өшірілген кезде жаңа объектілер шифрлаусыз жүктеледі, ал бұрын шифрланған объектілер шифрланған күйде қалады.

1. **Сақтау** түймесін басыңыз.

{/tab}

{tab(AWS CLI)}

1. Әлі орнатылмаған болса, {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]} орнатыңыз және баптаңыз.
1. Консольді ашып, бакеттің әдепкі шифрлауымен қажетті әрекетті орындаңыз:

   {tabs}

   {tab(Күйді білу)}

   ```console
   aws s3api get-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — шифрлау баптауларын көру қажет бакеттің аты.
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   {cut(Шифрлау баптауларын көру командасының мысалы)}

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

   {/cut}

   {/tab}

   {tab(Қосу)}

   Шифрлау қосылған кезде жаңа объектілер шифрлаумен жүктеледі, ал бұрын шифрланбаған объектілер шифрланбай қалады.

   ```console
   aws s3api put-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — шифрлауды қосу қажет бакеттің аты.
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   {cut(Шифрлауды қосу командасының мысалы)}

   ```console
   aws s3api put-bucket-encryption \
      --bucket my-bucket \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Команда жауап шығармайды.

   {/cut}

   {/tab}

   {tab(Өшіру)}

   Шифрлау өшірілген кезде жаңа объектілер шифрлаусыз жүктеледі, ал бұрын шифрланған объектілер шифрланған күйде қалады.

   ```console
   aws s3api delete-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — шифрлауды өшіру қажет бакеттің аты.
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   {cut(Шифрлауды өшіру командасының мысалы)}

   ```console
   aws s3api delete-bucket-encryption \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Команда жауап шығармайды.

   {/cut}

   {/tab}

   {/tabs}

{/tab}

{/tabs}
