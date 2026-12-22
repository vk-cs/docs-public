

<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Image-based қолданбаңызды Marketplace қызметіне қосу үшін [дайындық қадамдарын](#preparatory_steps) орындаңыз. Содан кейін:

1. [Қызметтік пакеттің файлдық құрылымының негізін жасаңыз](#service_pack_structure).
1. [Қызметтің конфигурациясын сипаттаңыз (тарифтік жоспарлар, опциялар)](#service_config).
1. [Қызметіңіз үшін инфрақұрылым конфигурациясын сипаттайтын Terraform манифесттерін жасаңыз](#service_infrastructure).
1. (Қалауыңыз бойынша) [Terraform манифестерінде бар ресурстардың дұрыс көрсетілгенін тексеріңіз](#check_existing_resources).
1. (Қалауыңыз бойынша) [Terraform манифесттерін жергілікті түрде тестілендіріңіз](#test_manifest_locally).
1. (Қалауыңыз бойынша) [Terraform манифесттерін орналастыру жүйесімен тестілендіріңіз](#test_manifest_with_deploy_system).
1. (Қалауыңыз бойынша) [Marketplace агентінің логтарын және жұмыс нәтижелерін қараңыз](#agent_log).
1. [Қызметтік пакетті Marketplace-ке жүктеңіз](#upload_package).
1. [Жарияланғанға дейін жүктелген қызметті тестілендіріңіз](#upload_test).
1. [Қызметтің образын жариялаңыз](#publish_service_image).
1. [Қызметті Marketplace-те жариялаңыз](#publish_service).

## Дайындық қадамдары {params[anchor=preparatory_steps]}

1. Қолданбаңыз [Marketplace қызметінің талаптарына](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/image_based) сәйкес келетініне көз жеткізіңіз.
1. Image-based қолданбаның образын VK Cloud жүйесіне [жасаңыз және жүктеңіз](../create-ib-app-image).
1. Қолданбаңыз үшін [тарификация түрін](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/billing) анықтаңыз, тарифтік [жоспарларды](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) және [опцияларды](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types) әзірлеңіз.
1. Жеткізуші кабинетіне [қосылыңыз](../../../connect).

## 1. Қызметтік пакеттің файлдық құрылымының негізін жасаңыз {params[anchor=service_pack_structure]}

Image-based қолданбаны Marketplace қызметіне жүктеу үшін қажетті барлық ақпарат белгілі бір файлдық құрылымы бар қызметтік пакет түрінде дайындалады.

<details>
<summary>Қызметтік пакеттің файлдық құрылымының мысалы</summary>


```text
image_based_service
├── images
│   └── icon.png
├── parameters
│   ├── api_requests_daily_limit.yaml
│   ├── checklists_per_product.yaml
│   ├── export_issues.yaml
│   ├── groups.yaml
│   ├── members.yaml
│   └── report_notifications.yaml
├── plans
│   ├── advanced
│   ├── basic
│   └── free
│       └── deployment
│           ├── deploy.tf
│           ├── settings.yaml
│       ├── display.yaml
│       └── plan.yaml
├── full_description.md
├── service.yaml
└── version.yaml
```
</details>

<warn>


Қызметтік пакеттің файлдары мен директорияларының атаулары үшін тек латын әріптерін және `_` таңбасын пайдаланыңыз.

</warn>

Файлдық құрылымды дайындау үшін:

1. `<ИМЯ_СЕРВИСА>` атты қызмет директориясын жасаңыз.
1. Қызмет директориясында `version.yaml` файлын жасаңыз. Файлда мынаны көрсетіңіз:

   ```yaml
   version: 0.0.1
   ```

1. `<ИМЯ_СЕРВИСА>` директориясында `images`, `parameters` және `plans` директорияларын жасаңыз.
1. `images` директориясына `.png` немесе `.svg` форматындағы қызмет иконкасы бар файлды орналастырыңыз. Файл өлшемі — 1 МБ-тан аспауы тиіс. Сурет ажыратымдылығы — кемінде 62 × 62 пиксель.

   Қызмет иконкасы қызмет карточкасында көрсетіледі:

   - Marketplace каталогында;
   - қызмет бетіндегі **Қызметтің сипаттамасы** қойыншасында.

## 2. Қызметтің конфигурациясын сипаттаңыз (тарифтік жоспарлар, опциялар) {params[anchor=service_config]}

Қызметтің конфигурациясы `.yaml` және `.md` форматындағы файлдар арқылы сипатталады.

1. `<ИМЯ_СЕРВИСА>` директориясында `service.yaml` файлын жасап, оны толтырыңыз.

   `service.yaml` файлы мыналарды қамтиды:
   - қызметтің жалпы параметрлері;
   - `plans` массиві түріндегі тарифтік жоспарлардың атаулары (бұдан әрі — `<ИМЯ_ПЛАНА>`);
   - `preview` секциясындағы `parameters` массиві түріндегі тарифтік опциялардың атаулары (бұдан әрі — `<ИМЯ_ОПЦИИ>`).

   `<ИМЯ_ПЛАНА>` және `<ИМЯ_ОПЦИИ>` тек қызметтік пакет ішінде қолданылады және Marketplace интерфейсінде көрсетілмейді.

   Файл құрылымы:

   ```yaml
   # Қызметтің жалпы параметрлері
   id: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
   revision: v. X.X
   name: <ИМЯ_СЕРВИСА>
   short_description: <КОРОТКОЕ_ОПИСАНИЕ>
   singleton: <ФЛАГ>                        # true | false
   auto_bind: <ФЛАГ>                        # true | false
   icon: <ФАЙЛ>                             # Қызмет иконкасы бар файлдың атауы
   help: <URL>                              # Қызмет құжаттамасына сілтеме
   bindable: <ФЛАГ>                         # true | false
   plan_updateable: <ФЛАГ>                  # true | false
   deactivatable: <ФЛАГ>                    # true | false
   bindings_retrievable: <ФЛАГ>             # true | false
   instances_retrievable: <ФЛАГ>            # true | false

   # plans массиві
   plans:
   - name: <ИМЯ_ПЛАНА_1>
   - name: <ИМЯ_ПЛАНА_2>

   # preview секциясы
   preview:
   parameters:
   - name: <ИМЯ_ОПЦИИ_1>
   - name: <ИМЯ_ОПЦИИ_2>
   - name: <ИМЯ_ОПЦИИ_3>
   ```

   <details>
   <summary>Қызметтің жалпы параметрлері</summary>


   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 20%;">
   <col style="width: 40%;">
   <col style="width: 20%;">
   <col style="width: 20%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Атауы</th>
   <th class="tableblock halign-left valign-top">Сипаттамасы</th>
   <th class="tableblock halign-left valign-top">Форматы</th>
   <th class="tableblock halign-left valign-top">Міндетті
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">UUID4 генераторының көмегімен жасалған қызметтің идентификаторы (ID) UUID4</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`revision`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Қызметтің ревизиясы. Ревизия мен қызметтің ID тіркесімі оның Marketplace шеңберіндегі бірегейлігін анықтайды. Қалған параметрлер қызметтің нақты ревизиясының сипаттамаларын білдіреді</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Қызметтің атауы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`short_description`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Қызметтің карточкасында көрсетілетін қысқаша сипаттама:
   
   * Marketplace каталогында;
   * қызмет бетіндегі **Қызмет сипаттамасы** қойындысында.
   
   Қызметтің толық сипаттамасы [full_description.md файлында](/kz/tools-for-using-services/vendor-account/reference/ib-apps-full-description) көрсетіледі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, 120 таңбаға дейін</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`singleton`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық платформаның бір жобасына қызметтің бір ғана инстансы шектелетінін немесе шектелмейтінін анықтайды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`auto_bind`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Қызметті орналастырғаннан кейін қызметтік байланыстыруды автоматты түрде жасау қажет пе екенін анықтайды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`icon`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">[Қызметтік пакеттің](../../../instructions/manage-ib-apps/ib-add) `images` директориясында орналасқан қызмет иконкасы файлының атауы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`help`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Қызмет құжаттамасының URL мекенжайы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, 512 таңбаға дейін</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`bindable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Осы қызмет үшін қызметтік байланыстыруларды жасауға болатынын анықтайды. Мәні `true` болуы тиіс</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`plan_updateable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы қызметті өшірместен бір тарифтік жоспардан екіншісіне өте алатынын анықтайды.
   
   Параметрдің мәні қызметтің барлық жоспарларына қолданылады.
   
   Image-based қосымшалар үшін мән `false` болуы тиіс</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`deactivatable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Қызметті пайдалануды уақытша тоқтатуға болатынын анықтайды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`bindings_retrievable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Алдыңғы әрекет сәтсіз аяқталған жағдайда, белгілі бір уақыт ішінде қызметтік байланыстыруды жасау әрекетін қайталау қажет пе екенін анықтайды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`instances_retrievable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Алдыңғы әрекет сәтсіз аяқталған жағдайда, белгілі бір уақыт ішінде қызмет инстансын жасау әрекетін қайталау қажет пе екенін анықтайды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`plans`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Қосымшаның [тарифтік жоспарларының атауларын](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#ib-apps-param-service-plans) қамтиды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`preview`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік жоспарлар матрицасы үшін [тарифтік опциялардың атауларын](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#service_options_for_matrix) қамтиды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
   </tr>
   </tbody>
   </table>
   
   <warn>

   
   
   `id` және `revision` параметрлерінің тіркесімі Marketplace шеңберінде бірегей болуы тиіс. Егер осындай идентификатор мен ревизиясы бар қосымша Marketplace-те бұрыннан бар болса, қызметтік пакет жаңартылмайды.
   
   

   </warn>
   
   `plans` және `preview` массивтерінде көрсетілген тарифтік жоспарлар мен опциялар негізінде [тарифтік жоспарлар матрицасы](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) құрылады.
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>plans массиві</summary>


   
   
   `plans` массивінде `name` кілттерінің көмегімен Marketplace пайдаланушысына қолжетімді болатын тарифтік жоспарлардың атаулары (`<ЖОСПАР_АТЫ>`) тізіледі.
   
   `plans` массивінің мысалы:
   
   ```yaml
   plans:
       - name: free
       - name: basic
   ```
   
   Бұл мысалда `free` және `basic` тарифтік жоспарлары тізілген. Олардың конфигурациялары `plans/free` және `plans/basic` директорияларында сипатталуы тиіс. Тарифтік жоспарлар матрицасында бұл жоспарлар `plans/free/plan.yaml` және `plans/basic/plan.yaml` файлдарының `description` параметрінде көрсетілген атаулармен беріледі.
   
   <warn>

   
   
   `plans` массивінде көрсетілмеген тарифтік жоспарлар Marketplace-тегі [тарифтік жоспарлар матрицасында](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) көрсетілмейді.
   
   

   </warn>
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>preview секциясы</summary>


   
   
   
   `preview` секциясы `parameters` массивін қамтиды. Бұл массивте `name` кілттерінің көмегімен Marketplace пайдаланушысына қолжетімді болатын тарифтік опциялардың атаулары (`<ОПЦИЯ_АТЫ>`) тізіледі. Массив бос болуы мүмкін.
   
   `preview` секциясының мысалы:
   
   ```yaml
   preview:
     parameters:
     - name: groups
     - name: products
   ```
   
   Бұл мысалда `groups` және `products` тарифтік опциялары тізілген. Олар `parameters` директориясында сәйкесінше `groups.yaml` және `products.yaml` файлдарында сипатталуы тиіс. Тарифтік жоспарлар матрицасында опциялар көрсетілген YAML-файлдардың `description` параметрінде берілген атаулармен көрсетіледі.
   
   <warn>

   
   
   `preview` секциясында көрсетілмеген тарифтік опциялар Marketplace-тегі [тарифтік жоспарлар матрицасында](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) көрсетілмейді.
   
   

   </warn>
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>service.yaml файлының мысалы</summary>


   
   
   
   
   ```yaml
   id: 72b70199-1823-40c8-aa7e-f43a23ddf380
   revision: v. 1.0
   name: VK Testers
   short_description: Мыңдаған бета-тестерлер қауымдастығы мен деректермен жұмыс істеуге арналған өз платформасы бар крауд-тестілеу бағдарламасы
   singleton: false
   auto_bind: true
   icon: icon.png
   help: http://vk.cc/vktesters_po_faq
   bindable: true
   plan_updateable: false
   deactivatable: false
   bindings_retrievable: true
   instances_retrievable: true
   
   plans:
   - name: free
   - name: basic
   
   preview:
     parameters:
     - name: api_requests_daily_limit
     - name: groups
     - name: products
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

1. `<ИМЯ_СЕРВИСА>` директориясында `full_description.md` файлын жасап, оны Markdown форматындағы қызмет сипаттамасымен толтырыңыз. Файл мазмұны оның Marketplace-тегі бетінде көрсетіледі.

   Файл құрылымы:

    ```md
   <!--Қызметтің 2-3 сөйлемнен тұратын қысқаша жалпы сипаттамасы-->

   <!--Жеткізушінің атауы-->

   ## Шешілетін міндеттер

   <!--Қызметті қандай міндеттерді шешу үшін пайдалануға болады-->

   ## Қызметтің сипаттамалары:

   <!--Техникалық сипаттамалар, кесте түрінде берген жөн-->

   <!--Инфрақұрылымға қойылатын талаптар, қандай ресурстар пайдаланылуы мүмкін-->

   # Тарификация ережелері

   <!--Қызмет қандай модель бойынша тарифтеледі, қандай тарифтік жоспарлар бар-->

   # Пайдалы сілтемелер

   <!--VK Cloud құжаттамасындағы Marketplace бөліміне сілтеме + жеткізуші порталындағы құжаттамаға сілтеме-->

   # Техникалық қолдау

   <!--Қызметтің техникалық қолдауы, VK Cloud техникалық қолдауы туралы ақпарат, қызметтің техникалық қолдау байланыстары-->

   # Лицензиялық келісім
   <!--VK Cloud және жеткізуші қызметінің заңды құжаттарына сілтеме-->
    ```

   <details>
   <summary>Қызмет туралы ақпарат</summary>


   
   
   
   
   
   Бөлімде келесі ақпарат көрсетіледі:
   
   * Қызметке қысқаша шолу: қызмет не екені, қандай міндеттерді шешуге көмектесетіні (негізгі пайдалану сценарийлері).
   * Жеткізуші кім:
   
     * Вендор.
     * Дистрибьютор.
     * VK.
   
      <info>

      
   
      Opensource-шешімдер үшін жеткізуші — VK.
   
      

      </info>
   * Жеткізуші туралы ақпарат (міндетті емес).
   
      <info>

      
   
      Opensource-шешімдер үшін жеткізуші туралы ақпарат көрсетілмейді.
   
      

      </info>
   * Қызмет сипаттамалары, мүмкіндігінше кесте түрінде.
   
     * Қызмет түрі: Image-based.
   
     * Қызмет нұсқасы (болған жағдайда). Мысалы, Usergate 7.01.
   
         <info>

         
   
         Қызмет нұсқасы оның конфигурациясында көрсетілген қызмет ревизиясы емес.
   
         

         </info>
     * ОЖ нұсқасы. Мысалы, Ubuntu 22.04.
     * Қызмет санаты. Мысалдар:
   
       * Аналитика.
       * Деректер қорлары.
       * Қауіпсіздік.
       * Әзірлеу құралдары.
       * VPN.
   
   * Қызметті орналастыру нұсқалары:
   
     * Бір ВМ.
     * Кластер.
   
   * Бұлттық платформаның қандай инфрақұрылымы пайдаланылады. Мысалы, ВМ, виртуалды желілер, DNS.
   * Желіге қойылатын талаптар:
   
     * ВМ сыртқы желіге қолжетімділігі болуы тиіс.
     * Ішкі желі баптауларында жеке DNS өшірулі болуы тиіс.
   
   * (Міндетті емес) Қызмет схемалары мен интерфейс скриншоттары.
   
   <details>
   <summary>Қызмет туралы ақпарат бөлімін толтыру мысалы (Markdown форматы)</summary>

   
   ```markdown
   UserGate NGFW интернет қауіптерінен қорғауды және интернетке қолжетімділікті басқаруды қамтамасыз ете отырып, UTM (Unified Threat Management) класының шешімдерінің барлық функцияларын қамтиды. UserGate NGFW шабуылдардан қорғауды, трафикті басқаруды, интернет пайдаланушыларын аутентификациялауды жүзеге асырады, сондай-ақ қызметкерлердің интернет-ресурстарға кіруінің қауіпсіздігін қамтамасыз етіп, оларды қауіпті және зиянды мазмұнды жүктеп алудан қорғайды.
   
   Қызмет жеткізушісі: UserGate компаниясы.
   
   ## Шешілетін міндеттер
   
   ### Желіаралық экран ретінде
   
   * Сыртқы интернет-кеңістікті ішкі немесе корпоративтік желіден физикалық шекарада бөлу.
   * Нақты қашықтағы пайдаланушылардың нақты ақпараттық жүйелерге қолжетімділігі мен аутентификациясын ұйымдастыруға арналған VPN-шлюз.
   * Site-to-Site VPN L2TP IPSec арқылы жергілікті инфрақұрылым-бұлт типті гибридті ортаны ұйымдастыру және филиалдарды орталықпен және VK Cloud бұлтымен біріктіру.
   
   ## Қызмет сипаттамалары:
   |                      |                  |
   |----------------------|------------------|
   | Қызмет түрі          |       Image-based|
   | ОЖ                   |              UGOS|
   | Қызмет нұсқасы       |     Usergate 7.01|
   | Қызмет санаты        |      Қауіпсіздік|
   
   > Image-based — VK Cloud инфрақұрылымында виртуалды машиналар образдары негізінде орналастырылатын қызмет түрі.
   <br>Бұл өнімнің жұмыс істеуі үшін пайдаланылады:
   > * Виртуалды машина.
   > * Виртуалды желілер.
   > * Floating IP-мекенжайлар.
   
   **Инфрақұрылымға қойылатын минималды талаптар**
   Виртуалды машиналар:
   * vCPU: 2.
   * RAM: 8 ГБ.
   * Дисктер өлшемі: кемінде 100 ГБ.
   * Желі:
       * ВМ сыртқы желіге қолжетімділігі болуы тиіс.
       * Ішкі желі баптауларында жеке DNS **өшірулі** болуы тиіс.
   ```
   
   
   </details>
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Тарификация ережелері</summary>


   
   
   
   
   
   
   
   Тарифтеу ережелері еркін түрде сипатталады. Мыналарды орындау ұсынылады:
   
   * [Тарифтеу түрін](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) көрсету.
   * Егер бірнеше тарифтік жоспар болса, олармен қайдан танысуға болатынын көрсету. Мысалы: «Тарифтеу ережелерімен қызмет бетіндегі тарифтік жоспарлар матрицасынан танысуға болады».
   * Ақылы тарифтік опциялар болса, олардың тарифтік жоспардың құнына қосымша тарифтелетінін айту.
   * Келісімшарттық бағасы бар тарифтік жоспарлар болса, оларды сипаттау.
   * Бұлттық платформа инфрақұрылымының құны бөлек тарифтелетінін түсіндіру.
   
   <warn>

   
   
   Егер image-based қосымша қызметті қосу кезінде көлемі мен құнын анықтау мүмкін емес бұлттық платформа инфрақұрылымын пайдаланса (мысалы, жұмыс барысында жинақталатын ақпаратты сақтау — бекаптар), бұл туралы тарифтеу ережелерінің сипаттамасында хабарлау қажет.
   
   

   </warn>
   
   Тарифтеу ережелері бөлімшесін толтыру мысалы (Markdown форматы):
   
   ```markdown
   # Тарифтеу ережелері
   Қызмет Bring Your Own License моделі бойынша ұсынылады. Тарифтеу тек тұтынылатын VK Cloud инфрақұрылымы үшін жүзеге асырылады. Оның құнын тарифтік жоспарды конфигурациялау шеберінің **Детализация** блогында бағалауға болады. Соңғы құн тарифтік жоспарды конфигурациялау шеберінің соңғы бетінде көрсетіледі.
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Пайдалы сілтемелер</summary>


   
   
   
   
   
   
   
   
   
   * Қызметпен жұмысты бастауды сипаттайтын қысқаша құжаттамаға сілтеме — [Қолданбалар дүкені қызметтерін баптау](/kz/applications-and-services/marketplace/initial-configuration) мақаласына сілтеме.
   * Қызметті әзірлеуші жариялаған толық құжаттамаға сілтеме.
   
   Пайдалы сілтемелер бөлімін толтыру мысалы (Markdown форматы):
   
   ```markdown
   # Пайдалы сілтемелер
   - [Алғашқы қадамдар бойынша құжаттама](<VK_CLOUD_ҚҰЖАТТАМА_ПОРТАЛЫНА_СІЛТЕМЕ> "VK Cloud құжаттама порталында") — инстансты орналастырғаннан кейін қолжетімділік алу, бастапқы баптау және қызметті пайдалана бастау бойынша нұсқаулар.
   - [Қызметтің толық құжаттамасы](<ӘЗІРЛЕУШІ_ҚҰЖАТТАМАСЫНА_СІЛТЕМЕ> "Жеткізушінің сайтында").
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Техникалық қолдау</summary>


   
   
   
   
   
   
   
   
   
   
   Бөлімде мыналар келтіріледі:
   
   * Қызметтің техникалық қолдауын алу ережелері.
   * Бұлттық платформа инфрақұрылымы бойынша техникалық қолдауды алу ережелері.
   * Техникалық қолдау байланыстары.
   
   Техникалық қолдау бөлімін толтыру мысалы (Markdown форматы):
   
   ```markdown
   # Техникалық қолдау
   UserGate NGFW техникалық қолдау қызметі өнім лицензиясымен бірге сатып алынады. Қолдауды жеткізуші [Техникалық қолдау порталында](https://support.usergate.com/ru) [Техникалық қолдау регламентіне](https://support.usergate.com/ru/technical-support-regulations) сәйкес көрсетеді.
   Сұрау бойынша VK Cloud [Professional Services тобы](https://cloud.vk.ru/professional-services/) UserGate NGFW үшін кеңейтілген техникалық қолдау көрсетеді.
   
   VK Cloud тобы VK Cloud инфрақұрылымының жұмыс істеуіне қатысты мәселелер бойынша техникалық қолдау көрсетеді. Қолдау көрсету шарттары мен хабарласу тәсілдері туралы ақпарат [Қолдау көрсету шарттары](/kz/start/support/support-info) бетінде орналасқан.
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Лицензиялық келісім</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   Бөлімде мыналар көрсетіледі:
   
   * Сілтемелер:
   
     * [Қолданбалар дүкенінің пайдаланушылық келісіміне](/kz/start/legal/offer/private-special-conditions/policy-marketplace).
     * Қызметтің пайдаланушылық келісіміне.
   
   * Open Source-шешімдер үшін — Open Source лицензиялары туралы дисклеймер.
   
   Лицензиялық келісім бөлімін толтыру мысалы (Markdown форматы):
   
   ```markdown
   # Лицензиялық келісім
   UserGate NGFW қызметін пайдалана отырып, сіз мыналармен келісесіз:
   - [Қолданбалар дүкенінің пайдаланушылық келісімі](https://cloud.vk.ru/docs/kz/start/legal/offer/private-special-conditions/policy-marketplace).
   - [UserGate NGFW пайдалануға арналған лицензиялық келісім](https://www.usergate.com/ru/usergate-eula).
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

1. `parameters` директориясында әрбір [тарифтік опция](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types) үшін `<ИМЯ_ОПЦИИ>.yaml` файлын жасап, оны [мысалдарға](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/tariff-options-examples) сәйкес толтырыңыз.

   Қаражаттың артық жұмсалуына жол бермеу үшін ақылы тарифтік опциялар үшін тестілеу кезеңіне арналған қызметтің ең төменгі құнын көрсетіңіз.

1. `plans` директориясында әрбір тарифтік жоспар үшін `<ИМЯ_ПЛАНА>` директориясын жасаңыз. Әрбір `<ИМЯ_ПЛАНА>` директориясында `plan.yaml` файлын жасап, толтырыңыз:

   Файл құрылымы:

   ```yaml
   # Тарифтік жоспардың жалпы параметрлері
   id: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
   revision: v. X.X
   name: <ИМЯ_ПЛАНА>
   description: <КОРОТКОЕ_ОПИСАНИЕ>
   free: <ФЛАГ> # true | false

   # billing секциясы
   billing:
   cost: <СТОИМОСТЬ>
   refundable: <ФЛАГ> # true | false
   billing_cycle_flat: <ДЛИНА_ОТЧЕТНОГО_ПЕРИОДА>

   # parameters_patch секциясы
   parameters_patch:
   users:
      schema.const: 5000
   volume_data_size:
      schema.default: 550
      schema.minimum: 550
   ```

   <details>
   <summary>Тарифтік жоспардың жалпы параметрлері</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top"> Атауы</th>
   <th class="tableblock halign-left valign-top"> Сипаттамасы</th>
   <th class="tableblock halign-left valign-top"> Форматы</th>
   <th class="tableblock halign-left valign-top"> Міндетті
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `id`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> UUID4 генераторының көмегімен жасалған тарифтік жоспардың идентификаторы (ID) UUID4</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string (UUID4)`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `revision`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Тарифтік жоспардың ревизиясы. Ревизия мен тарифтік жоспар ID-сының тіркесімі оның қызмет шеңберіндегі бірегейлігін анықтайды. Қалған параметрлер тарифтік жоспардың нақты ревизиясының сипаттамаларын білдіреді.
   
   <warn>

   
   
   Егер осы қызметте осындай идентификатор мен ревизиясы бар тарифтік жоспар бұрыннан бар болса, жоспар жаңартылмайды
   
   

   </warn></p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, 255 таңбаға дейін</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Marketplace интерфейсінде көрсетілмейтін тарифтік жоспардың техникалық атауы. Тек латын әріптерін және `_` таңбасын қамтуы мүмкін</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, 255 таңбаға дейін</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `description`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Marketplace интерфейсінде көрсетілетін тарифтік жоспардың атауы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, 255 таңбаға дейін</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `free`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Тарифтік жоспардың тегін екенін немесе емес екенін анықтайды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `boolean`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `billing`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Ақылы тарифтік опцияларды есепке алмай тарифтік жоспардың құнын анықтайтын [тарифтік жоспардың billing секциясы](#plan_billing)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `parameters_patch`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Нақты жоспар үшін тарифтік опциялардың параметрлерін таңдамалы түрде қайта анықтайтын [parameters_patch секциясы](#plan_options)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `resource_usages`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Кейін төленетін тарифтік опциялардың тізімі.
   
   <warn>

   
   
   Алдын ала төленетін тарифтік опциялары бар тарифтік жоспар үшін көрсетуге болмайды
   
   

   </warn></p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Иә — кейін төленетін опциялары бар жоспар үшін</p></td>
   </tr>
   </tbody>
   </table>
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   (Қалауыңыз бойынша) Егер тарифтік жоспар тегін болса, [resource_usage секциясында](../../../reference/ib-apps-reference/ib-plan#plan_parameters) кейін төлемді тарифтік опцияларды тізіп көрсетіңіз.

      Бір тарифтік жоспар шеңберінде тек бір [тарификация](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) түріндегі опцияларға ғана рұқсат етіледі: алдын ала төлемді опциялары бар тарифтік жоспар немесе кейін төлемді опциялары бар тарифтік жоспар.

   
   </details>

   <details>
   <summary>Тарифтік жоспардың billing секциясы</summary>


   Ақылы тарифтік опцияларды есептемей, есепті кезең үшін тарифтік жоспардың құнын көрсетіңіз.

   Тарифтік жоспардың нөлдік емес құнын тек алдын ала төлемді [тарификация](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) түрі үшін ғана көрсетуге болады. [Бөлінген бонустық қаражатты](#preparatory_steps) тиімді пайдалану үшін Marketplace-те қызметті тестілеу кезеңіне арналған тарифтік жоспардың тестілік құнын көрсетіңіз.

   <warn>

   

   VK Cloud платформасының есептеу ресурстарын пайдалану құны қызметтің тарифтік жоспарының құнына кірмейді.

   

   </warn>

   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Секция параметрлері:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 23.0769%;">
   <col style="width: 38.4615%;">
   <col style="width: 15.3846%;">
   <col style="width: 7.6923%;">
   <col style="width: 15.3847%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Атауы</th>
   <th class="tableblock halign-left valign-top">Сипаттамасы</th>
   <th class="tableblock halign-left valign-top">Форматы</th>
   <th class="tableblock halign-left valign-top">Міндетті</th>
   <th class="tableblock halign-left valign-top">Әдепкі мәні
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Ақылы тарифтік опцияларды есепке алмай, есептік кезең үшін тарифтік жоспардың құны. Marketplace орналастырылған елдің валютасында көрсетіледі.
   
   Тегін тарифтік жоспар үшін — `0`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`float`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`refundable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы тарифтік жоспарды өзгерткенде немесе қызмет инстансын жойғанда, есептік кезеңнің қалған күндері үшін ақшаны жобаның бонустық шотына қайтару керектігін анықтайды.
   
   Параметр пайдаланушы тарифтік жоспарды өзгерткенде (тарифтік опцияларды өңдегенде немесе жаңасына ауысқанда) қызмет үшін төлем алынатын күнге әсер етеді:
   
   - Егер `true` болса, күн өзгермейді.
   - Егер `false` болса, күн тарифтік жоспар өзгерген күнге дейін жаңартылады
   </p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`true`
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`billing_cycle_flat`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтеу үшін есептік кезеңнің ұзақтығы.
   
   Жазу форматы: `<АЙ_САНЫ> mons <КҮН_САНЫ> days`. Мысалы, `1 mons 15 days`, `30 days`.
   
   <info>

   
   
   `mons` айындағы күндер саны күнтізбелік мән негізінде есептеледі, сондықтан `1 mons 0 days` және `0 mons 31 days` кезеңдері бір-біріне тең емес.
   
   

   </info></p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`1 mons 0 days`</p></td>
   </tr>
   </tbody>
   </table>
   
   `billing` секциясын толтыру мысалы:
   
   ```yaml
   billing:
     cost: 2000
     refundable: true
     billing_cycle_flat: 1 mons 0 days
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>parameters_patch секциясы</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Секцияда тарифтік жоспар үшін тарифтік опциялардың параметрлері — жекелеген параметрлер немесе тарифтік опция сипаттамасының бүкіл секциялары — таңдамалы түрде қайта анықталады.
   
   <tabs>
   <tablist>
   <tab>Тарифтік опциялардың жекелеген параметрлерін қайта анықтау</tab>
   <tab>Тарифтік опция секциясын толығымен қайта анықтау</tab>
   </tablist>
   <tabpanel>
   
   
   
   Қайта анықталатын әрбір параметр үшін оның атауы түбірлік секцияға дейінгі жолмен бірге көрсетіледі. Параметр атауы мен оның ата-секцияларының атаулары нүктемен бөлінеді.
   
   Тарифтік опциялардың параметрлерін қайта анықтау мысалы:
   
   ```yaml
   parameters_patch:
     users:
       schema.const: 5000
     volume_data_size:
       schema.default: 550
       schema.minimum: 550
   ```
   
   Бұл мысалда жаңа мәндерді мыналар алады:
   
   - `users` тарифтік опциясының `schema` секциясындағы `cost` параметрі;
   - `volume_data_size` тарифтік опциясының `schema` секциясындағы `default` және `minimum` параметрлері.
   
   Тарифтік опция түріне байланысты мүмкін параметрлер [Тарифтік опцияның YAML-файлы](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/tariff-options) бөлімінде келтірілген.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Қайта анықталатын тарифтік опция секциясы тарифтік опцияның YAML-файлындағыдай форматта көрсетіледі.
   
   Тарифтік опцияның `billing` секциясын қайта анықтау мысалы:
   
   ```yaml
   parameters_patch:
     assemblies_size:
       billing:
         base: 25
         cost: 0
         unit:
           size: 100
   ```
   
   Бұл мысалда `assemblies_size` тарифтік опциясының `billing` секциясы толығымен жаңасына ауыстырылады.
   
   
   
   </tabpanel>
   </tabs>
   
   <warn>

   
   Секцияны толығымен және осы секциядағы жекелеген параметрді бір мезгілде қайта анықтауға тыйым салынады.
   

   </warn>
   
   `parameters_patch` секциясында көрсетілген параметр мәндері тарифтік опциялардың YAML-файлдарындағы мәндерден басым болады.
   
   Тарифтік жоспарларда бір-бірінен айтарлықтай ерекшеленетін опциялар қолданылса:
   
   - Әрбір опцияны `parameters` директориясында жеке YAML-файлмен сипаттау ұсынылады.
   - Барлық тарифтік жоспарлар үшін бір тарифтік опцияны сипаттап, оның параметрлерінің көпшілігін әртүрлі тарифтік жоспарларда қайта анықтау ұсынылмайды.
   
   
   
   
   
   
   
   
   
   
   
   
   

   (Қалауыңыз бойынша) [parameters_patch секциясында](../../../reference/ib-apps-reference/ib-plan#plan_options) `<ИМЯ_ПЛАНА>` тарифтік жоспары үшін тарифтік опциялардың қажетті параметрлерін қайта анықтаңыз.

   
   </details>

   <details>
   <summary>plan.yaml файлының мысалы</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   ```yaml
   id: b2b42648-XXXX-b4cddbf010b2
   revision: v. 1.0
   name: basic
   description: Негізгі
   free: false
   
   billing:
     cost: 2000
     refundable: true
     billing_cycle_flat: 1 mons
   
   parameters_patch:
     users:
       schema.const: 5000
     volume_data_size:
       schema.default: 550
       schema.minimum: 550
   ```
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

1. `<ИМЯ_ПЛАНА>` директориясында тарифтік жоспардың конфигурация шеберінің сипаттамасы бар `display.yaml` файлын жасап, толтырыңыз. Тарифтік жоспардың конфигурация шебері қызметті қосу немесе тарифтік жоспарды жаңарту кезінде Marketplace-те көрсетіледі.

   <details>
   <summary>pages массиві</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Массив тарифтік жоспар үшін конфигурациялау шеберінің беттерін сипаттайды. Әр бетте тарифтік опциялардың бір немесе бірнеше тобы көрсетіледі. Беттердің максималды саны — 5.
   
   <warn>

   
   
   Жоспардың әрбір тарифтік опциясы тек бір ғана топқа кіруі тиіс.
   
   

   </warn>
   
   `pages` массивінің параметрлері:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Атауы</th>
   <th class="tableblock halign-left valign-top">Сипаттамасы</th>
   <th class="tableblock halign-left valign-top">Форматы</th>
   <th class="tableblock halign-left valign-top">Міндетті
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурациялау шебері бетінің атауы, 32 таңбадан аспайды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурациялау шеберінің нақты бетінде көрсетілетін тарифтік опциялар топтары</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups.name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опциялар тобының атауы, 255 таңбадан аспайды</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Топқа кіретін тарифтік опциялардың атауларының тізімі.</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тізім, тізім элементі — `string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters.name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Осы опцияның YAML-файлының атауымен сәйкес келетін тарифтік опцияның атауы: `<ОПЦИЯ_АТЫ>`.</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
   </tr>
   </tbody>
   </table>
   
   Әдепкі бойынша тарифтік жоспарды конфигурациялау шеберінде `pages` массивінде көрсетілген тарифтік опциялар топтарының (`groups`) барлығы көрсетіледі. Шарттарға байланысты топтарды көрсету немесе жасыру үшін [when құрылымы](#when_construction) пайдаланылады.
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>entities массиві</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Массив тарифтік жоспар шеңберінде тарифтелетін VK Cloud инфрақұрылымының элементтерін сипаттайды.
   
   <warn>

   
   
   [Terraform манифесттері](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) `entities` массивіндегі инфрақұрылым элементтерінің сипаттамасын қамтуы тиіс.
   
   

   </warn>
   
   Әдепкі бойынша тарифтік жоспарды конфигурациялау шеберінде `entities` массивінде сипатталған инфрақұрылымның барлық элементтерінің құны көрсетіледі. Шарттарға байланысты инфрақұрылым құнын көрсету немесе жасыру үшін [when құрылымы](#when_construction) пайдаланылады.
   
   `entities` массивінің жалпы параметрлері:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Атауы</th>
   <th class="tableblock halign-left valign-top">Сипаттамасы</th>
   <th class="tableblock halign-left valign-top">Форматы</th>
   <th class="tableblock halign-left valign-top">Міндетті
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`entity`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Инфрақұрылым элементінің түрі:
   
   * `vm` — ВМ.
   * `load_balancing` — жүктеме балансирлеуші.
   * `floating_ip` — сыртқы IP-мекенжай.</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`description`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Инфрақұрылым элементінің сипаттамасы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/no.svg "inline")</p></td>
   </tr>
   </tbody>
   </table>
   
   **Сервисті баптау** бетін тарифтік жоспарды конфигурациялау шеберінде сипаттау мысалы:
   
   ```yaml
   pages:
   - name: Сервисті баптау # Бет атауы
     groups:
     - name: Сервер # Тарифтік опциялар тобының атауы
       parameters:
       - name: network # Тарифтік опция атауы
       - name: vm
       - name: az
   
     - name: Жүйелік диск
       parameters:
       - name: volume_size
       - name: volume_type
   ```
   
   
   
   
   
   
   
   
   

   <details>
   <summary>ВМ</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   ВМ үшін `entities` массивінің параметрлері:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Атауы</th>
   <th class="tableblock halign-left valign-top">Сипаттамасы</th>
   <th class="tableblock halign-left valign-top">Форматы</th>
   <th class="tableblock halign-left valign-top">Міндетті
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">ВМ саны, `const` немесе `param` параметрімен беріледі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">ВМ саны</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Мәні ВМ санын анықтайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`flavor`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">ВМ түрі, `const` немесе `param` параметрімен беріледі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">[ВМ конфигурациясы үлгісінің ID](/kz/tools-for-using-services/cli/openstack-cli#openstack-example)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">ВМ түрін сипаттайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`): `datasource.type` = `flavor`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">ВМ дисктері. Әр диск `type` және `size` секцияларымен сипатталады</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline"), егер `pages` массивінде `datasource.type` = `volume_type` түріндегі опция көрсетілсе
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі, `const` немесе `param` параметрімен беріледі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі.
   
   Мүмкін мәндер:
   
   * `ceph-ssd` — SSD түріндегі диск.
   * `ceph-hdd` — HDD түріндегі диск.
   * `high-iops` — High-IOPS SSD түріндегі диск (жоғары өнімді SSD).</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрін сипаттайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`): `datasource.type` = `volume_type`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі, `const` немесе `param` параметрімен беріледі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Мәні диск өлшемін анықтайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
   </tr>
   </tbody>
   </table>
   
   <warn>

   
   
   Егер тарифтік жоспардың `pages` массивінде диск түрін сипаттайтын `datasource` түріндегі тарифтік опция пайдаланылса, ВМ сипаттамасындағы `disks` массиві міндетті болып табылады.
   
   

   </warn>
   
   Тарифтік жоспарды конфигурациялау шебері үшін ВМ сипаттамасының мысалы:
   
   ```yaml
   entities:
     - entity: vm
       description: Виртуалды машина
       count:
         const: 1
       flavor:
         param: ds-flavor # Тарифтік опция атауы
       disks:
         - type:
             param: root_type
           size:
             param: root_size
         - type:
             param: data_type
           size:
             param: data_size
   ```
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Жүктеме теңгерушісі</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Жүктеме балансирлеуші үшін `entities` массивінің параметрлері:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Атауы</th>
   <th class="tableblock halign-left valign-top">Сипаттамасы</th>
   <th class="tableblock halign-left valign-top">Форматы</th>
   <th class="tableblock halign-left valign-top">Міндетті
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Жүктеме балансирлеушілерінің саны, `const` немесе `param` параметрімен беріледі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Балансирлеушілер саны</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Мәні балансирлеушілер санын анықтайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
   </tr>
   </tbody>
   </table>
   
   Тарифтік жоспарды конфигурациялау шебері үшін жүктеме балансирлеушінің сипаттамасының мысалы:
   
   ```yaml
   entities:
     - entity: load_balancing
       count:
         param: number_balancing # Тарифтік опция атауы
   ```
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Сыртқы IP-мекенжай</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Сыртқы IP-мекенжай үшін `entities` массивінің параметрлері:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Атауы</th>
   <th class="tableblock halign-left valign-top">Сипаттамасы</th>
   <th class="tableblock halign-left valign-top">Форматы</th>
   <th class="tableblock halign-left valign-top">Міндетті
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сыртқы IP-мекенжайлардың саны, `const` немесе `param` параметрімен беріледі</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сыртқы IP-мекенжайлар саны</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Мәні сыртқы IP-мекенжайлар санын анықтайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
   </tr>
   </tbody>
   </table>
   
   Тарифтік жоспарды конфигурациялау шебері үшін сыртқы IP-мекенжайдың сипаттамасының мысалы:
   
   ```yaml
   entities:
     - entity: floating_ip
       count:
         const: 1
   ```
   
   
   
   
   
   

   
   </details>

   
   </details>

   <details>
   <summary>when конструкциясы</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   `when` құрылымы тарифтік жоспар шеберін көрсету кезіндегі шартты тармақталуды басқарады. Ол мыналарды қамтиды:
   
   * Шарт түрі:
   
     * `when.in` — `key` және `values` параметрлерінде берілген мәндердің теңдігін тексеру. `key` мәні `values` мәндерінің кем дегенде біреуіне тең болса, шарт орындалады.
     * `when.not_in` — `key` және `values` параметрлерінде берілген мәндердің тең еместігін тексеру. `key` мәні `values` мәндерінің ешқайсысына тең болмаса, шарт орындалады.
   
   * Өлшемшарттар. `key` және `values` параметрлерінің бірімен беріледі:
   
     * `param` параметрі арқылы — нақты тарифтік опцияның мәнін пайдалану үшін.
     * `const` параметрі арқылы — тіркелген мәнді пайдалану үшін.
   
     `key` ішінде бір мән, `values` ішінде бір немесе бірнеше мән көрсетуге болады.
   
   YAML форматындағы `when` құрылымы:
   
   ```yaml
   when:
     in: # немесе not_in
       key:
         param: <ОПЦИЯ_АТЫ> # немесе const: <МӘН>
       values:
         - const: <МӘН>
         - param: <ОПЦИЯ_АТЫ>
         ...
   ```
   Мұндағы:
   
   * `<ОПЦИЯ_АТЫ>` — осы опцияның YAML-файлының атауымен сәйкес келетін тарифтік опцияның атауы.
   * `<МӘН>` — тіркелген мән.
   
   <warn>

   
   
   [Terraform манифестеріндегі](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) ресурстар `when` құрылымдарында берілген шарттарды ескере отырып сипатталуы тиіс.
   
   

   </warn>
   
   
   
   
   

   <details>
   <summary>pages массивіндегі when конструкциясы</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   `pages` массивінде `when` құрылымы тарифтік жоспарды конфигурациялау шеберінде тарифтік опциялар тобын көрсету қажет пе екенін анықтайтын шартты беру үшін пайдаланылады.
   
   <warn>

   
   
   Топтарды көрсету шарттарында иерархияның тек бірінші деңгейіне қолдау көрсетіледі. Егер топта `when` құрылымы көрсетілсе, `parameters` массивінде тізілген осы топтың тарифтік опцияларын басқа топтардағы `when` құрылымында пайдалануға болмайды.
   
   

   </warn>
   
   Бір тарифтік опция әртүрлі топтардағы `when` құрылымдарында пайдаланылуы мүмкін. Тарифтік опцияның мәніне байланысты конфигурациялау шеберінде сол немесе басқа топтар көрсетіледі.
   
   `when` құрылымы пайдаланылғанда, мына шарттар бір мезгілде орындалса, тарифтік опциялар топтары бар бет жасырылады:
   
   * Бір бет шеңберінде барлық топтарда `when` құрылымы бар.
   * Тарифтік жоспарды конфигурациялау шеберінде осы беттегі барлық топтардың шарттары орындалмайтындай тарифтік опция мәндері берілген.
   
   `pages` массивінде `when` құрылымын пайдалану мысалы:
   
   ```yaml
   pages:
   - name: Бекап баптаулары # Бет атауы
     groups:
     - name: High-frequency бекап # Тарифтік опциялар тобының атауы
       parameters:
       - name: frequency_per_day # Тарифтік опция атауы
       when:
         in:
           key:
             param: backup_method # Тарифтік опция атауы
           values:
             - const: high-frequency
   ```
   
   Бұл мысалда пайдаланушы конфигурациялау шеберінде `backup_method` тарифтік опциясы үшін `high-frequency` мәнін таңдаса, `frequency_per_day` тарифтік опциясы бар `High-frequency бекап` тобы көрсетіледі. Содан кейін пайдаланушы бекап жасау жиілігін таңдай алады.
   
   `backup_method` тарифтік опциясы:
   
   * басқа топтардағы `when` құрылымында пайдаланылуы мүмкін;
   * басқа топтың `parameters` массивінде көрсетілуі тиіс.
   
   `frequency_per_day` тарифтік опциясы басқа топтарда пайдаланылмауы мүмкін:
   
   * `when` құрылымында — себебі шарттар иерархиясының тек бір деңгейіне қолдау көрсетіледі;
   * `parameters` ішінде — себебі бір тарифтік опция тек бір топта ғана көрсетілуі мүмкін.
   
   
   
   

   
   </details>

   <details>
   <summary>entities массивіндегі when конструкциясы</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   `entities` массивінде `when` құрылымы `entities` массивінде сипатталған инфрақұрылым элементінің құнын тарифтік жоспарды конфигурациялау шеберінде көрсету қажет пе екенін анықтайтын шартты беру үшін пайдаланылады.
   
   `entities` массивінде `when` құрылымын пайдалану мысалы:
   
   ```yaml
   entities:
     - entity: vm
       description: alkair_software
       when:
         in:
           key:
             param: need_install_alkair_software # Тарифтік опция атауы
           values:
             - const: true
       flavor:
         const: 6a7a0690-943a-4921-936e-2849970ccfba # ВМ түрі (CPU, RAM). Бұл мысалда 2 CPU және 3 ГБ RAM бар ВМ
       count:
         const: 1
       disks:
         - type:
             const: high-iops # Диск түрі
           size:
             const: 500 # Диск өлшемі
   ```
   
   Бұл мысалда Алькаир БҚ үшін ВМ құнын көрсету баптамасы берілген. Егер пайдаланушы `need_install_alkair_software` тарифтік опциясы үшін `true` мәнін таңдаса, тарифтік жоспарды конфигурациялау шеберінде `entities.entity` элементінде сипатталған ВМ құны көрсетіледі.
   
   
   

   
   </details>

   
   </details>

## 3. Қызмет үшін инфрақұрылым конфигурациясын сипаттайтын Terraform манифестерін жасаңыз {params[anchor=service_infrastructure]}

   1. `plans/<ИМЯ_ПЛАНА>` директориясында `deployment` директориясын жасаңыз.
   1. `deployment` директориясында мынаны жасап, толтырыңыз:

      - `<ИМЯ_ПЛАНА>` тарифтік жоспарын Marketplace-те орналастыру процесі мен инфрақұрылымын сипаттайтын [Terraform манифесімен](../../../reference/ib-apps-reference/tf-manifest) `deploy.tf` файлы.

         <info>

         

         Бірнеше манифестпен жұмыс істеу де қолдау көрсетіледі.

         

         </info>

      - (Қалауыңыз бойынша) манифестті орындау баптаулары бар [settings.yaml файлы](../../../reference/ib-apps-reference/tfmanifest_settings). Егер қызметтік пакетте `settings.yaml` файлы болмаса, Terraform манифестеріне әдепкі параметр мәндері қолданылады.

## 4. (Қалауыңыз бойынша) Terraform манифестерінде бар ресурстардың дұрыс көрсетілгенін тексеріңіз {params[anchor=check_existing_resources]}

Terraform манифестерін тестілеу уақытын қысқарту және дұрыс емес конфигурациямен ресурс жасау әрекеттерін болдырмау үшін манифестерді тестілеуден бұрын оларда VK Cloud жүйесінде бұрыннан бар ресурстардың параметрлері дұрыс көрсетілгенін тексеру ұсынылады, мысалы: ВМ түрі, қызмет образы және т.б.

1. Бұрын жасалмаған болса, [Terraform орнатыңыз және ортаны баптаңыз](/kz/tools-for-using-services/terraform/quick-start).
1. Жұмыс директориясында мына команданы орындаңыз:

   ```console
   terraform init
   ```

1. Жұмыс директориясында `main.tf` файлын жасаңыз.
1. `main.tf` файлына [VK CS провайдерінің қажетті деректер көздеріне](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs/data-sources) өтінімдерді орналастырыңыз.

   [vkcs_compute_flavor](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs/data-sources) деректер көзіне өтінім мысалы:

   ```hcl
   data "vkcs_compute_flavor" "compute" {
   flavor_id = "4e115a9b-XXXX-95cf130d63c7"
   }
   ```

   Бұл мысалда ID-сы `4e115a9b-XXXX-95cf130d63c7` болатын ВМ түрінің VK Cloud жүйесінде бар екені тексеріледі.

1. Жұмыс директориясында мына команданы орындаңыз:

   ```console
   terraform apply
   ```

   Растауды сұрағанда `yes` деп енгізіңіз.

1. Операцияның аяқталуын күтіңіз. Деректер көздеріне өтінім жасағанда қателер болмағанына көз жеткізіңіз.

## 5. (Қалауыңыз бойынша) Terraform манифестерін жергілікті түрде тестілендіріңіз {params[anchor=test_manifest_locally]}

Қолданбаңыздың әрбір тарифтік жоспары үшін `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf` Terraform манифестерін [нұсқаулықты](../local-tfmanifest-testing) пайдаланып жергілікті түрде тестілендіріңіз.

## 6. (Қалауыңыз бойынша) Terraform манифестерін орналастыру жүйесімен тестілендіріңіз {params[anchor=test_manifest_with_deploy_system]}

Қызметтік пакетті Marketplace-ке жүктеуден бұрын қолданбаңыздың әрбір жоспары үшін `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf` Terraform манифестерінің әрқайсысын орналастыру жүйесінің API көмегімен тестілендіріңіз:

1. Бұрын жасалмаған болса, API арқылы қолжетімділікті [қосыңыз](/kz/tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate).
1. API-ге қолжетімділік токенін [алыңыз](/kz/tools-for-using-services/api/rest-api/case-keystone-token#rest-api-keystone-token-gen).
1. Манифестердің бірін — `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf` — орналастыру жүйесіне [жүктеңіз](../../../reference/ib-apps-reference/test-tfmanifest#upload_terraform_manifest).
1. Жүктелген манифестің ағымдағы конфигурациясын [тексеріңіз](../../../reference/ib-apps-reference/test-tfmanifest#check_terraform_configuration).
1. Қызмет инстансын [жасаңыз](../../../reference/ib-apps-reference/test-tfmanifest#create_service_instance).
1. Инстансты жасау барысында және жасалғаннан кейін оның күйін [тексеріңіз](../../../reference/ib-apps-reference/test-tfmanifest#check_instance_status). Егер күйі `failed` болса, инстанстың логтарынан қате сипаттамасын [табыңыз](../../../reference/ib-apps-reference/test-tfmanifest#deploysystemtest_log).
1. Қызмет инстансын [жойыңыз](../../../reference/ib-apps-reference/test-tfmanifest#delete_service_instance).
1. Жойылған қызмет инстансының күйін [тексеріңіз](../../../reference/ib-apps-reference/test-tfmanifest#check_instance_status). Егер күйі `failed` болса, инстанстың логтарынан қате сипаттамасын [табыңыз](../../../reference/ib-apps-reference/test-tfmanifest#deploysystemtest_log).

Қолданбаңыздың қалған тарифтік жоспарлары үшін манифестерді де осылайша тестілендіріңіз.

## 7. (Қалауыңыз бойынша) Marketplace агентінің логтарын және жұмыс нәтижелерін қараңыз {params[anchor=agent_log]}

Marketplace агентінің логтары мен жұмыс нәтижелерін қарау арқылы қызмет инстансын орналастыру кезіндегі қателерді анықтауға болады. Олар қолданбаңызды орналастыру кезінде [ivkcs_agent_exec](/kz/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_agent_exec) ресурсы арқылы орындалатын [скрипттер](../../../reference/ib-apps-reference/tfmanifest_script) пайдаланылса, қолжетімді болады.

Агенттің логтары мен жұмыс нәтижелерін қарау үшін:

1. Агент орнатылған [ВМ-ге қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) қашықтан қолжетімділік хаттамасы арқылы немесе VK Cloud жеке кабинетіндегі VNC-консоль көмегімен.

   Агент орнатылған ВМ-нің атауы `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf` манифестіндегі `ivkcs_agent_init` немесе `ivkcs_user_data` ресурсында беріледі.

1. Логтарды қарау үшін `journalctl -u sower` командасын орындаңыз.
1. Нәтижелерді қарау үшін `/etc/sower/result` директориясына өтіңіз.

## 8. Қызметтік пакетті Marketplace-ке жүктеңіз {params[anchor=upload_package]}

1. Қызметтік пакетті, яғни қызметтің конфигурациялық файлдары мен Terraform манифестері бар `<ИМЯ_СЕРВИСА>` директориясын zip-архивке ораңыз. Архив өлшемі 30 МБ-тан аспауы тиіс.
1. Архивті Marketplace-ке мына тәсілдердің бірімен жүктеңіз:

   <tabs>
   <tablist>
   <tab>Жеткізуші кабинеті</tab>
   <tab>Infra API</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. **Қосымшалар дүкені** бөлімінде **Жеткізуші кабинетіне өту** түймесін басыңыз.
   1. **Сервистерді басқару** қойыншасында **Сервис қосу** түймесін басыңыз.
   1. Жүйеге жүктеу үшін құрылғыңыздан zip-архивті таңдаңыз.
   1. **Қосу** түймесін басыңыз.

   Осыдан кейін қосылған қызмет сервистер тізімінде `Жасырын` күйінде пайда болады. Жүктелген архив файлы валидацияға жіберіледі.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Infra API қызметіне мына параметрлермен сұрау жіберіңіз:

   - Сұрау әдісі: `POST`.
   - Сұрау жолы: `https://<ХОСТ_VK_CLOUD>/marketplace/api/infra-api/api/v1-public/product`.

      Мұнда `<ХОСТ_VK_CLOUD>` — VK CLOUD платформасының домендік атауы `https://cloud.vk.ru`.

   - Сұрау денесі: zip-архив.
   - `x-service-token`: `<СЕРВИСНЫЙ_КЛЮЧ>` — [дайындық кезеңінде](#preparatory_steps) Marketplace-тен алынған қызметтік кілт.

   Қызметтік пакетті Marketplace-ке жүктеу сұранысының мысалы:

   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product \
   -H 'x-service-token: <SERVICE_TOKEN>' \
   -F "upload=@/home/VKservice.zip"
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product ^
   -H "x-service-token: <SERVICE_TOKEN>" ^
   -F "upload=@/home/VKservice.zip"
   ```

   
   
   </tabpanel>
   </tabs>

   Жауаптың HTTP-кодтары:

      - `204` — қызметтік пакет жүктелді.
      - `400`, `404`, `500` — сұранысты орындау қатесі.
      - `401` — авторизация қатесі.

   Тарифтік жоспарлар мен қызмет опцияларын сипаттайтын конфигурациялық файлдар image-based брокерге, Terraform манифестері — орналастыру жүйесіне беріледі.

   
   
   </tabpanel>
   </tabs>

   Marketplace-ке жүктелген қызметтік пакет алдымен тестілік кеңістікке түседі, жарияланғаннан кейін — ашық кеңістікке.

1. Қызметті жүктеу аяқталғаннан кейін VK Cloud жеке кабинетіне кіріп, қызмет Marketplace-те көрсетілетінін тексеріңіз. Жүктелген қызмет тек [қызметтік кілтте](#preparatory_steps) көрсетілген Marketplace тестілік кеңістіктерінің пайдаланушыларына ғана қолжетімді болады.

   Егер жүктегеннен кейін қызмет Marketplace-те көрсетілмесе, жеке кабинеттен шығып, қайта кіріңіз.

## 9. Жарияланғанға дейін жүктелген қызметті тестілендіріңіз {params[anchor=upload_test]}

<info>


Қызметті тестілеу үшін Marketplace-тен [дайындық кезеңінде](#preparatory_steps) алынған бонустарды пайдаланыңыз.

</info>

Қызметтің Marketplace тестілік кеңістігінде қалай жұмыс істейтінін тексеру үшін:

1. VK Cloud жеке кабинетінің **Қосымшалар дүкені** бөліміне [өтіңіз](https://kz.cloud.vk.kz/app/services/marketplace).
1. **Барлық шешімдер** түймесін басыңыз.
1. Қызметіңіздің карточкасын басып, **Тарифтік жоспарлар** қойыншасына өтіңіз.
1. Әр тарифтік жоспардың конфигурация шебері дұрыс көрсетілетінін тексеріңіз.
1. Қызметті қосыңыз. Қызмет инстансын орналастыру сәтті орындалғанын тексеріңіз.

   Қызмет инстансын орналастыру кезінде манифестте сипатталған ресурсты жасау мүмкін болмаса, орналастыру жүйесі қызметті орналастыру процесін қайта іске қосады. Қайталау әрекеттері 1,5 сағатқа дейін уақыт алуы мүмкін және оларды [settings.yaml файлында](../../../reference/ib-apps-reference/tfmanifest_settings) өшіруге болады.

   <warn>

   

   Қызметті орналастырудың әр жаңа әрекетінде барлық бар ресурстар жойылып, қайта жасалады.

   

   </warn>

1. Қызметті қосу кезінде қате орын алса, [нұсқаулықты](../service-logs) пайдаланып логтерді қараңыз.
1. Қызмет инстансын жаңартыңыз:

   1. Ағымдағы тарифтік жоспардың тарифтік опцияларының мәндерін өзгертіңіз.
   1. Жаңа тарифтік жоспарға өтіңіз.

   Манифестте сипатталған ресурс параметрлерін өзгерту қызмет инстансын қайта орнату процесін іске қосады.

   <warn>

   

   Қызмет инстансының конфигурациясын жаңартқанда орналастыру жүйесі тек өзгертілген ресурстарды жаңартады.

   

   </warn>

   Орналастыру жүйесі ресурстарды жаңарта алмаса, оны қайта жасап көреді. Қайталау әрекеттерін ескере отырып, қызмет инстансының конфигурациясын жаңарту процесі 1,5 сағатқа дейін уақыт алуы мүмкін. Қайталау әрекеттерін [settings.yaml файлында](../../../reference/ib-apps-reference/tfmanifest_settings) өшіруге болады.

1. Қызметтің негізгі пайдаланушы сценарийлерін тексеріңіз.
1. Қызмет инстансын [жойыңыз](/kz/applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-delete).
1. (Қалауыңыз бойынша) Қызмет конфигурациясын [жаңартыңыз](/kz/tools-for-using-services/vendor-account/instructions/manage-ib-apps/update-ib-app).

   1. Тестілеу нәтижесінде мұндай қажеттілік туындаса, қызмет конфигурациясын өзгертіңіз.
   1. Тестілеу және отладка кезінде қызмет конфигурациясында қызмет құны үшін тестілік мәндер берілген болса, оларды өңдеңіз.

   <warn>

   

   Қызметтік пакетті жаңартқан болсаңыз, қызметтің ревизиясы ([revision параметрі](../../../reference/ib-apps-reference/ib-apps-param)) да жаңартылғанын тексеріңіз.

   

   </warn>

## 10. Қызметтің образын жариялаңыз {params[anchor=publish_service_image]}

1. [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз.

   Хатта қызметтің образ ID-сын көрсетіңіз.

   Көрсетілген образ жарияланып, бұлттық платформаның барлық пайдаланушыларына қолжетімді болады. Жауап хатында қызметтің публичный образының ID-сы жіберіледі.

1. [Terraform манифесттерінде](../../../reference/ib-apps-reference/tf-manifest) `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf` қызметтің образ ID-сын қызметтің публичный образының ID-сына өзгертіңіз.
1. [service.yaml файлында](../../../reference/ib-apps-reference/ib-apps-param) қызметтің жаңа ревизиясын көрсетіңіз.
1. Қызметтің публичный образының ID-сы бар қызметтік пакетті жеткізуші кабинеты арқылы немесе Infra API қызметіне сұрау жіберу арқылы Marketplace-ке [жүктеңіз](#upload_package).

## 11. Қызметті Marketplace-те жариялаңыз {params[anchor=publish_service]}

[marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта қызметтің ID-сын және оның ревизиясын көрсетіңіз.

Қызметтік пакет модерациядан өткізіледі. Осыдан кейін қызмет Marketplace-те жарияланады.

Жарияланатын қызмет ревизиясы Marketplace тестілік кеңістігінен [қызметтік кілтте](#preparatory_steps) көрсетілген ашық кеңістікке ауыстырылады. Қызмет осы ашық кеңістікке қолжетімділігі бар барлық пайдаланушыларға қолжетімді болады.

<warn>



Ашық кеңістіктерде қызметтің соңғы жарияланған ревизиясы ғана қолжетімді.

</warn>
