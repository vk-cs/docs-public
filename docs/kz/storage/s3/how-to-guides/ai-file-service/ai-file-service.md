# Файлдік қызметті Foundation Models және MCP көмегімен жасау {params[number=1;position=prefix;anchor=ai-file-service-mcp]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage көмегімен файлдық қызметті жасауға болады, мұнда объектілік сақтау құрылғысы деректерді сақтаудың негізгі жүйесі болып табылады, ал Foundation Models және MCP (Model Context Protocol) қолданбаны әзірлеу мен деплойдауды жеделдетеді. VK Object Storage S3-үйлесімді API қамтамасыз етеді, бұл файлдарды жүктеп салу, жүктеу және басқару үшін стандартты SDK (мысалы, Python үшін Boto3) пайдалануға мүмкіндік береді.

Мысал ретінде кейіннен мына деректер қолданылады:

- Бакет атауы: `ai-file-service-bucket`
- Аймақ: `ru-msk` (Мәскеу)
- Endpoint URL: `https://hb.ru-msk.vkcloud-storage.ru`
- S3-кілттер: `<ACCESS_KEY>` және `<SECRET_KEY>`

<warn>


`<ACCESS_KEY>` және `<SECRET_KEY>` мәндері — сынақтық плейсхолдерлер. VK Cloud жобасында жасалған кілттердің нақты мәндерін пайдаланыңыз.

</warn>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=ai-file-service-mcp-prepare]}

1. VK Object Storage қызметіне аккаунт жасаңыз, егер ол әлі жасалмаса:
   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
   1. Жобаны таңдаңыз.
   1. **Object Storage** → **Аккаунтар** бөліміне өтіңіз.
   1. **Добавить аккаунт** немесе **Добавить** түймесін басыңыз.
   1. Аккаунт атауын қойыңыз.
   1. **Создать** түймесін басыңыз.
   1. Ашылған терезеде қолжетімділік кілтінің идентификаторын (**Access Key ID**) және құпия кілтті (**Secret Key**) көшіріп сақтаңыз.

      <warn>

      
      Терезе жабылғаннан кейін құпия кілтті қалпына келтіру мүмкін емес. Кілт жоғалған жағдайда жаңасын жасаңыз.
      

      </warn>

1. Мәскеу аймағында [бакет жасаңыз](../../instructions/buckets/create-bucket#s3-instructions-create-bucket) `ai-file-service-bucket`.
1. [AWS CLI](../../../../tools-for-using-services/cli/aws-cli) орнатылғанын және жасалған VK Object Storage аккаунтымен жұмыс істеуге бапталғанын тексеріңіз.
1. Бакетке қосылу деректерін конфигурацияға көрсетіңіз:

   ```txt
   [default]
   region = ru-msk
   output = json
   s3 =
       addressing_style = path
   ```

1. Python 3.10+ және `pip` пакеттік менеджері орнатылғанын тексеріңіз.
1. Boto3 — Python үшін ресми SDK орнатыңыз:

   ```console
   pip install boto3
   ```

1. VK Cloud Foundation Models және MCP-серверіне қолжетімділігіңіз бар екенін тексеріңіз.

## 1. Foundation Models көмегімен қолданба жасаңыз {params[number=1.2;position=prefix;anchor=ai-file-service-mcp-step1]}

Файлдық қызметтің қаңқасын жасау үшін Foundation Models пайдаланыңыз. Модель үшін тапсырманы сипаттайтын промпт құрастырыңыз: S3-үйлесімді сақтау құрылғысында сақталатын файлдарды жүктеп салу, жүктеу және оларға сілтемелер алу функциялары бар Python (Flask/FastAPI) веб-қолданбасы.

Foundation Models үшін промпт мысалы:

```text
Python (FastAPI) негізінде файлдық қызмет үшін веб-қолданба жаса.
Қолданба мыналарды орындауы тиіс:
- Файлдарды HTTP POST-сұранысы арқылы қабылдап, оларды S3-үйлесімді сақтау құрылғысына (Boto3) жүктеп салу.
- Жүктеп салынған файлдардың тізімін қайтару.
- Файлдарды жүктеп алу үшін presigned URL жасау.
- Конфигурация үшін орта айнымалыларын пайдалану (endpoint, access key, secret key, bucket name).
```

Жасалған кодты жобаның директориясына сақтаңыз, мысалы `ai-file-service/`.

## 2. VK Object Storage сақтау құрылғысына файлдарды жүктеп салуды баптаңыз {params[number=1.3;position=prefix;anchor=ai-file-service-mcp-step2]}

VK Object Storage қызметімен Boto3 арқылы жұмыс істеуге қолданбаны баптаңыз. SDK-ның стандартты AWS эндпоинттеріне қосылу әрекеттерін болдырмау үшін S3-клиентті `endpoint_url` және `region_name` көрсете отырып инициализациялаңыз.

Boto3 клиентін инициализациялау мысалы:

```python
import boto3
from botocore.client import Config
import os

# Орта айнымалыларынан алынған тіркелгі деректері мен параметрлер
access_key = os.environ.get('S3_ACCESS_KEY')
secret_key = os.environ.get('S3_SECRET_KEY')
endpoint_url = os.environ.get('S3_ENDPOINT_URL', 'https://hb.ru-msk.vkcloud-storage.ru')
region_name = os.environ.get('S3_REGION', 'ru-msk')
bucket_name = os.environ.get('S3_BUCKET_NAME', 'ai-file-service-bucket')

# S3 клиентін инициализациялау
s3_client = boto3.client(
    's3',
    endpoint_url=endpoint_url,
    aws_access_key_id=access_key,
    aws_secret_access_key=secret_key,
    region_name=region_name,
    config=Config(s3={'addressing_style': 'path'}, request_checksum_calculation="when_required", response_checksum_validation=None)
)
```

Файлды бакетке жүктеп салу функциясының мысалы:

```python
def upload_file(file_data: bytes, object_key: str) -> str:
    """Файлды VK Object Storage сақтау құрылғысына жүктеп салады және объект кілтін қайтарады."""
    s3_client.put_object(
        Bucket=bucket_name,
        Key=object_key,
        Body=file_data
    )
    return object_key
```

Файлды жүктеп алу үшін presigned URL жасау функциясының мысалы:

```python
def generate_download_url(object_key: str, expiration: int = 3600) -> str:
    """Файлды жүктеп алу үшін presigned URL жасайды."""
    url = s3_client.generate_presigned_url(
        'get_object',
        Params={'Bucket': bucket_name, 'Key': object_key},
        ExpiresIn=expiration
    )
    return url
```

Жүктеп салынған файлдардың тізімін алу функциясының мысалы:

```python
def list_files() -> list:
    """Бакеттегі объектілердің тізімін қайтарады."""
    response = s3_client.list_objects_v2(Bucket=bucket_name)
    if 'Contents' in response:
        return [obj['Key'] for obj in response['Contents']]
    return []
```

Қолданба үшін орта айнымалыларын баптаңыз:

```console
export S3_ACCESS_KEY=<ACCESS_KEY>
export S3_SECRET_KEY=<SECRET_KEY>
export S3_ENDPOINT_URL=https://hb.ru-msk.vkcloud-storage.ru
export S3_REGION=ru-msk
export S3_BUCKET_NAME=ai-file-service-bucket
```

## 3. Файлдарды сақтау мен сілтемелерді алуды тексеріңіз {params[number=1.4;position=prefix;anchor=ai-file-service-mcp-step3]}

Қолданбаны локально іске қосыңыз және VK Object Storage қызметімен жұмысты тексеріңіз.

1. Қолданбаны іске қосыңыз:

   ```console
   cd ai-file-service
   uvicorn main:app --host 0.0.0.0 --port 8000
   ```

1. HTTP-сұраныс арқылы сынақ файлын жүктеп салыңыз:

   ```console
   curl -X POST http://localhost:8000/upload \
     -F "file=@test-document.txt"
   ```

   <details>
   <summary>Жауап мысалы</summary>


   ```json
   {
     "message": "File uploaded successfully",
     "key": "test-document.txt"
   }
   ```

   
   </details>

1. AWS CLI көмегімен файл бакетте пайда болғанын тексеріңіз:

   ```console
   aws s3 ls s3://ai-file-service-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   <details>
   <summary>Команда шығысының мысалы</summary>


   ```console
   2025-01-15 12:00:00         42 test-document.txt
   ```

   
   </details>

1. Файлды жүктеп алу үшін presigned URL сұраңыз:

   ```console
   curl http://localhost:8000/download-url/test-document.txt
   ```

   <details>
   <summary>Жауап мысалы</summary>


   ```json
   {
     "url": "https://hb.ru-msk.vkcloud-storage.ru/ai-file-service-bucket/test-document.txt?X-Amz-Algorithm=..."
   }
   ```

   
   </details>

1. Файлды алынған сілтеме бойынша жүктеп алыңыз және мазмұны түпнұсқамен сәйкес келетінін тексеріңіз.

## 4. MCP-серверін қосыңыз {params[number=1.5;position=prefix;anchor=ai-file-service-mcp-step4]}

MCP (Model Context Protocol) қолданбаны жинау мен деплойдауды автоматтандыруға мүмкіндік береді. VK Cloud инфрақұрылымын біртұтас интерфейс арқылы басқару үшін MCP-серверін жобаңызға қосыңыз.

1. MCP-клиентті орнатыңыз және VK Cloud MCP-серверіне қосылуды баптаңыз.
1. VK Object Storage қызметімен жұмыс істеу үшін MCP-серверін баптаңыз: MCP конфигурациясында endpoint URL, қолжетімділік кілттері және `ai-file-service-bucket` бакетінің атауын көрсетіңіз.
1. MCP-серверінің VK Cloud ресурстарына қолжетімділігі бар екенін тексеріңіз: контейнерлік қолданбаларды жасай алуы және басқара алуы, бакеттердің конфигурациясын оқи алуы тиіс.

## 5. MCP арқылы қолданбаны Container Apps ішінде жинаңыз және деплойлаңыз {params[number=1.6;position=prefix;anchor=ai-file-service-mcp-step5]}

Docker-бейнесін жинауды және қолданбаны Container Apps ішіне деплойдауды автоматтандыру үшін MCP пайдаланыңыз.

1. Қолданба үшін `Dockerfile` жасаңыз:

   ```dockerfile
   FROM python:3.12-slim

   WORKDIR /app

   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt

   COPY . .

   CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
   ```

1. `requirements.txt` файлын жасаңыз:

   ```txt
   fastapi
   uvicorn
   boto3
   python-multipart
   ```

1. MCP-сервері арқылы бейнені жинауды және Container Apps ішіне деплойдауды орындаңыз.
1. Орта айнымалыларын контейнерлік қолданбаға беріңіз:

   - `S3_ACCESS_KEY` — `<ACCESS_KEY>`
   - `S3_SECRET_KEY` — `<SECRET_KEY>`
   - `S3_ENDPOINT_URL` — `https://hb.ru-msk.vkcloud-storage.ru`
   - `S3_REGION` — `ru-msk`
   - `S3_BUCKET_NAME` — `ai-file-service-bucket`

   <warn>

   
   Қолжетімділік кілттерін қолданба кодында немесе ашық репозиторийлерде сақтамаңыз. Орта айнымалыларын немесе Container Apps құпияларын (секреттерін) пайдаланыңыз.
   

   </warn>

## 6. Қолданбаның жұмысын және VK Object Storage ішіндегі деректерді сақтауды тексеріңіз {params[number=1.7;position=prefix;anchor=ai-file-service-mcp-check]}

1. Container Apps ішінде орналастырылған қолданбаның URL мекенжайын алыңыз.
1. Орналастырылған қолданба арқылы сынақ файлын жүктеп салыңыз:

   ```console
   curl -X POST https://<URL_ПРИЛОЖЕНИЯ>/upload \
     -F "file=@test-document.txt"
   ```

1. Файлдың `ai-file-service-bucket` бакетінде пайда болғанын тексеріңіз:

   ```console
   aws s3 ls s3://ai-file-service-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

1. Қолданба API арқылы файлдардың тізімін сұраңыз:

   ```console
   curl https://<URL_ПРИЛОЖЕНИЯ>/files
   ```

   <details>
   <summary>Жауап мысалы</summary>


   ```json
   {
     "files": ["test-document.txt"]
   }
   ```

   
   </details>

1. Presigned URL алыңыз және сақтау құрылғысының дұрыс жұмыс істеуіне көз жеткізу үшін файлды жүктеп алыңыз:

   ```console
   curl https://<URL_ПРИЛОЖЕНИЯ>/download-url/test-document.txt
   ```

1. Файлды алынған сілтеме бойынша жүктеп алыңыз және мазмұнын тексеріңіз.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.8;position=prefix;anchor=ai-file-service-mcp-delete]}

Жасалған ресурстар [тарифтеленеді](../../tariffication#s3-tariffication). Егер олар сізге қажет болмаса:

- Container Apps ішіндегі контейнерлік қолданбаны жойыңыз.
- [Бакетті жойыңыз](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete) `ai-file-service-bucket`.