

<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Marketplace сервисі мен SaaS-қосымша [SaaS-брокер](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_vendor_index_type_services) арқылы VK OSB протоколы бойынша өзара әрекеттеседі. Протоколды VK Cloud платформасы ұсынады.

SaaS-брокерге қойылатын талаптар:

* Брокер сервис инстанстарының өмірлік циклін сипаттайтын әдістерді іске асыруы тиіс. Әдістер сызбада көрсетілген.

    <details>
    <summary>Брокердің Marketplace және SaaS-қосымшамен өзара әрекеттесу сызбасы</summary>


    <img src="../assets/SaaS_broker.png" alt="" class="pp-img--align-left pp-img-noBorder" />

    
    </details>

* Брокерде сенімді сертификаттау орталығы берген сертификаты бар қауіпсіз HTTPS протоколы бойынша аутентификация бапталуы тиіс.

    <err>

    

    Өздігінен қол қойылған сертификаттарды пайдалануға тыйым салынады.

    

    </err>

SaaS-қосымшаның жеткізушісі SaaS-брокерді толықтай өздігінен немесе VK Cloud платформасы ұсынатын қалып негізінде әзірлейді. Қалыпта дүкен мен брокер арасындағы өзара әрекеттесу әлдеқашан іске асырылған. Оны брокердің нақты SaaS-қосымшамен өзара әрекеттесу сипаттамасымен толықтыру қажет. Қалып Python тілінде [FastAPI](https://fastapi.tiangolo.com/tutorial/first-steps) фреймворкі негізінде әзірленген.

Бұл нұсқаулық VK Cloud ұсынған қалып негізінде SaaS-брокерді әзірлеу жағдайына арналған.

## Дайындық қадамдары

1. [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта мыналарды сұраңыз:
   * VK OSB протоколын;
   * SaaS-брокерді әзірлеуге арналған қалыпты;
   * Marketplace-тің тестілік және ашық namespace атауларын және оларға қолжетімділікті.

1. VK Cloud платформасында [тіркеліңіз](/kz/intro/onboarding/account). VK Cloud тіркелгісі дүкендегі қолданбаны тестілеу үшін қажет.

## 1. Сервис конфигурациясын сипаттаңыз (тарифтік жоспарлар, опциялар) {params[anchor=service_config]}

1. `catalog_<ИМЯ_СЕРВИСА>.json` файлын жасаңыз.
1. JSON-файлда сервистің конфигурациясын келесі құрылымды пайдаланып сипаттаңыз:

    
    
    ```json
    {
        "services": [
        {
        <ПАРАМЕТРЫ_СЕРВИСА>,
        "preview": {
            "parameters": [
                {
                "name": "<ИМЯ_ОПЦИИ_1>" // Имя первой тарифной опции
                },
                {
                "name": "<ИМЯ_ОПЦИИ_2>" // Имя второй тарифной опции
                },
                ...
            ]
            },
        "plans": [
            { // Описание первого тарифного плана
                <ПАРАМЕТРЫ_ПЛАНА>,
                "display": {
                },
                "billing": {
                },
                "schemas": {
                }
            },
            { // Описание второго тарифного плана
                <ПАРАМЕТРЫ_ПЛАНА>,
                "display": {
                },
                "billing": {
                },
                "schemas": {
                }
            },
            ...
            ]
        }
        ]
    }
    ```
    
    Мұнда:
    
    * `<ПАРАМЕТРЫ_СЕРВИСА>` — [сервис параметрлері](../../reference/saas-apps-reference/saas-param).
    * `preview` және `plans` секциялары бірге [тарифтік жоспарлар матрицасының](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) көрінісін анықтайды. Матрицада `plans` секциясында көрсетілген барлық тарифтік жоспарлар және `preview` секциясында көрсетілген тарифтік опциялар бейнеленеді.
    * `preview` секциясының `parameters` массиві тарифтік опциялардың атауларын қамтиды, бос болуы мүмкін. Бұл атаулар тек конфигурациялық JSON-файлында қолданылады. Дүкен интерфейсінде тарифтік опциялар осы опциялардың [schemas секциясындағы](../../reference/saas-apps-reference/schemas-section) `description` параметрімен берілген атаулармен көрсетіледі.
    * `plans` секциясы тарифтік жоспарлар мен олардың опцияларын сипаттайды және әр жоспар үшін келесі блоктарды қамтиды:
    
      * `<ПАРАМЕТРЫ_ПЛАНА>` — [жоспар параметрлері](../../reference/saas-apps-reference/saas-plan).
      * [display секциясы](../../reference/saas-apps-reference/display-section) тарифтік жоспарды конфигурациялау шеберін сипаттайды.
      * [billing секциясы](../../reference/saas-apps-reference/billing-section) жоспар мен оның опцияларының құны және тарификациялау тәсілі туралы ақпаратты қамтиды.
      * [schemas секциясы](../../reference/saas-apps-reference/schemas-section) жоспардың тарифтік опцияларын тізімдейді.
    
    <details>
    <summary>Конфигурациялық JSON-файлдың мысалы</summary>

    
    ```json
    {
      "services": [
        {
          "id": "04527a41-XXXX-57e1aecb3ebc",
          "revision": "v. 1.0",
          "name": "VK Testers",
          "short_description": "Көпмыңдық бета-тестілеушілер қауымдастығы және деректермен жұмыс істеуге арналған жеке платформасы бар крауд-тестілеу бағдарламасы",
          "full_description": "Біз тестілеу процесін ұйымдастыруға арналған ыңғайлы баг-трекерді ұсынамыз:\n   - API көмегімен процестерді автоматтандыру\n   - Жобаларды икемді баптау\n   - Сыртқы таск-трекерлермен интеграция\n   - Тестілік жинақтарды дистрибуциялау\n   - Баг-трекердің десктоп және мобильді нұсқалары",
          "singleton": false,
          "auto_bind": true,
          "icon": "https://vk.ru/images/bugs/vktesters_logo.svg",
          "help": "http://vk.cc/vktesters_po_faq",
          "bindable": true,
          "plan_updateable": true,
          "deactivatable": false,
          "bindings_retrievable": true,
          "instances_retrievable": true,
          "preview": {
            "parameters": [
              {
                "name": "api_requests_daily_limit"
              },
              {
                "name": "products"
              },
              {
                "name": "members"
              }
            ]
          },
          "plans": [
            {
              "id": "f6593bfb-c0b8-40a3-8b82-c05e07f6ae9a",
              "revision": "v. 2.0",
              "name": "free",
              "description": "Тегін",
              "free": true,
              "metadata": {
                "test_ns": ["test"],
                "prod_ns": ["vkcs_ru"]
              },
              "refundable": true,
              "billing_cycle_flat": "1 mons",
              "display": {
                "pages": [
                  {
                    "name": "Баптаулар",
                    "index": 0,
                    "groups": [
                      {
                        "name": "",
                        "index": 0,
                        "parameters": [
                          {
                            "name": "api_requests_daily_limit",
                            "index": 0
                          },
                          {
                            "name": "groups",
                            "index": 1
                          },
                          {
                            "name": "products",
                            "index": 2
                          },
                          {
                            "name": "members",
                            "index": 3
                          }
                        ]
                      }
                    ]
                  }
                ]
              }
              "billing": {
                "cost": 0,
                "options": {
                  "products": {
                    "base": 5,
                    "cost": 100,
                    "unit": {
                      "size": 10
                    }
                  },
                  "groups": {
                    "base": 0,
                    "cost": 200,
                    "unit": {
                      "size": 5
                    }
                  },
                  "members": {
                    "base": 5,
                    "cost": 100,
                    "unit": {
                      "size": 1
                    }
                  },
                  "checklists_per_product": {
                    "base": 2,
                    "cost": 50,
                    "unit": {
                      "size": 1
                    }
                  },
                  "api_requests_daily_limit": {
                    "base": 1000,
                    "cost": 50,
                    "unit": {
                      "size": 1000,
                      "measurement": "Тәулігіне сұраулар"
                    }
                  }
                }
              },
              "schemas": {
                "service_instance": {
                  "create": {
                    "parameters": {
                      "$schema": "http://json-schema.org/draft-04/schema#",
                      "type": "object",
                      "properties": {
                        "products": {
                          "description": "Өнімдер саны",
                          "hint": "Платформада тестіленетін жобалардың шекті саны: өнімдерге есептер мен чек-парақтар бекітіледі, сондай-ақ жинақтар жүктеледі.",
                          "type": "integer",
                          "minimum": 0,
                          "default": 0
                        },
                        "groups": {
                          "type": "integer",
                          "description": "Пайдаланушылар топтарының саны",
                          "hint": "Тапсырыс беруші қызметкерлерін таңдалған өнімдерде әртүрлі құқықтары бар жеке топтарға бөлу мүмкіндігі. Құрал қолжетімділіктер мен тестіленетін өнімдерді көрсетілген критерийлер бойынша топтарға біріктіріп, құрылымдауға мүмкіндік береді, бұл бақылау деңгейін арттырады.",
                          "minimum": 0,
                          "default": 0
                        },
                        "members": {
                          "type": "integer",
                          "description": "Қатысушылар саны",
                          "hint": "Тапсырыс беруші компания қызметкерлерінің саны, олар тестілеу инфрақұрылымын пайдаланып, VK Testers тестілеушілерінен келіп түсетін есептерді өңдей алады.",
                          "minimum": 0,
                          "default": 0
                        },
                        "checklists_per_product": {
                          "type": "integer",
                          "description": "Бір өнімге шаққандағы чек-парақтар саны",
                          "hint": "Чек-парақ — өнімді тестілеу кезінде орындалуы тиіс әрекеттер тізімі. Чек-парақтардың көбірек болуы VK Testers қатысушылары жүргізетін тексерулерді жақсырақ құрылымдауға мүмкіндік береді.",
                          "minimum": 0,
                          "default": 0
                        },
                        "api_requests_daily_limit": {
                          "type": "integer",
                          "description": "Ашық API-ге қолжетімділік",
                          "hint": "Ашық API тестілеу платформасын компанияңыздағы қолданыстағы шешімдердің жұмысына енгізуге көмектеседі. Сұрауларға арналған тәуліктік лимиттің ұлғаюы бір уақытта көбірек интеграцияны қолдауға мүмкіндік береді.",
                          "minimum": 0,
                          "default": 0
                        },
                        "report_notifications": {
                          "type": "boolean",
                          "description": "Жаңа есептер туралы хабарландырулар",
                          "hint": "Компания қызметкерлері үшін жаңа есептердің пайда болуы туралы лезде хабарландыруларды баптау.",
                          "const": false
                        }
                      }
                    }
                  },
                  "update": {
                    "parameters": {
                      "$schema": "http://json-schema.org/draft-04/schema#",
                      "type": "object",
                      "properties": {
                        "products": {
                          "description": "Өнімдер саны",
                          "hint": "Платформада тестіленетін жобалардың шекті саны: өнімдерге есептер мен чек-парақтар бекітіледі, сондай-ақ жинақтар жүктеледі.",
                          "type": "integer",
                          "minimum": 0,
                          "default": 0
                        },
                        "groups": {
                          "type": "integer",
                          "description": "Пайдаланушылар топтарының саны",
                          "hint": "Тапсырыс беруші қызметкерлерін таңдалған өнімдерде әртүрлі құқықтары бар жеке топтарға бөлу мүмкіндігі. Құрал қолжетімділіктер мен тестіленетін өнімдерді көрсетілген критерийлер бойынша топтарға біріктіріп, құрылымдауға мүмкіндік береді, бұл бақылау деңгейін арттырады.",
                          "minimum": 0,
                          "default": 0
                        },
                        "members": {
                          "type": "integer",
                          "description": "Қатысушылар саны",
                          "hint": "Тапсырыс беруші компания қызметкерлерінің саны, олар тестілеу инфрақұрылымын пайдаланып, VK Testers тестілеушілерінен келіп түсетін есептерді өңдей алады.",
                          "minimum": 0,
                          "default": 0
                        },
                        "checklists_per_product": {
                          "type": "integer",
                          "description": "Бір өнімге шаққандағы чек-парақтар саны",
                          "hint": "Чек-парақ — өнімді тестілеу кезінде орындалуы тиіс әрекеттер тізімі. Чек-парақтардың көбірек болуы VK Testers қатысушылары жүргізетін тексерулерді жақсырақ құрылымдауға мүмкіндік береді.",
                          "minimum": 0,
                          "default": 0
                        },
                        "api_requests_daily_limit": {
                          "type": "integer",
                          "description": "Ашық API-ге қолжетімділік",
                          "hint": "Ашық API тестілеу платформасын компанияңыздағы қолданыстағы шешімдердің жұмысына енгізуге көмектеседі. Сұрауларға арналған тәуліктік лимиттің ұлғаюы бір уақытта көбірек интеграцияны қолдауға мүмкіндік береді.",
                          "minimum": 0,
                          "default": 0
                        },
                        "report_notifications": {
                          "type": "boolean",
                          "description": "Жаңа есептер туралы хабарландырулар",
                          "hint": "Компания қызметкерлері үшін жаңа есептердің пайда болуы туралы лезде хабарландыруларды баптау.",
                          "const": false
                        }
                      }
                    }
                  }
                },
                "service_binding": {
                  "create": {
                    "parameters": {
                      "type": "object",
                      "properties": {
                      }
                    }
                  }
                }
              }
            }
          ]
        }
      ]
    }
    ```
    
    
    </details>
    
    
    
    

## 2. SaaS-брокерді әзірлеңіз {params[anchor=saas_broker]}

1. Сервисіңіздің API-імен өзара әрекеттесуге арналған клиентті әзірлеңіз.
1. Брокер мен сервистің өзара әрекеттесуін сипаттайтын сервистік менеджерді әзірлеңіз. Ол үшін келесі әдістерді іске асырыңыз:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 25%;">
   <col style="width: 75%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Әдіс</th>
   <th class="tableblock halign-left valign-top">Кіріс деректері</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тенантты немесе аккаунтты жасау</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * Сервисті қосу кезінде дүкен қалыптастыратын сервис инстансының OSB ID-і. OSB ID сервис инстансының ID-ін қалыптастыруы үшін SaaS-қосымшаға беріледі. Сервис инстансының ID-і төменде кестеде сипатталған әдістерде қолданылады.
   * Тарифтік жоспардың ID-і.
   * Сервис конфигурациясының JSON-файлындағы [plans.schemas.service_instance.create](../../reference/saas-apps-reference/schemas-section) бөлімінде сипатталған жоспардың тарифтік опциялары.
   * (Опционалды) Пайдаланушы туралы ақпаратты қамтитын контекст: электрондық пошта, [жобаның бірегей идентификаторы (PID)](/kz/tools-for-using-services/account/instructions/project-settings/manage#project-pid-view)</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тенантты немесе аккаунтты жаңарту</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * Сервис инстансының ID-і.
   * Тарифтік жоспардың ID-і.
   * Сервис конфигурациясының JSON-файлындағы [plans.schemas.service_instance.update](../../reference/saas-apps-reference/schemas-section) бөлімінде сипатталған жоспардың тарифтік опциялары</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тенантты немесе аккаунтты алу және жою</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансының ID-і</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сервистік байланыстарды (bindings) жасау</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * Сервис инстансының ID-і.
   * Сервис конфигурациясының JSON-файлындағы [plans.schemas.service_binding.create](../../reference/saas-apps-reference/schemas-section) бөлімінде сипатталған сервистік байланыстардың параметрлері.
   * (Опционалды) Пайдаланушы туралы ақпаратты қамтитын контекст: электрондық пошта, [жобаның бірегей идентификаторы (PID)](/kz/tools-for-using-services/account/instructions/project-settings/manage#project-pid-view)</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сервистік байланыстарды алу және жою</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * Сервис инстансының ID-і.
   * Сервистік байланыстың ID-і</p></td>
   </tr>
   </tbody>
   </table>

1. Клиентті сервистік менеджерге интеграциялаңыз.
1. Брокерде аутентификацияны баптаңыз.

1. Егер SaaS-қосымшада постоплаталық тарифтік опциялар болса және олар бойынша метрикалар [pull-моделі](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_pull) бойынша жиналса, қосымша әрекеттерді орындаңыз:

    1. Сервистік менеджерде SaaS-қосымшаның нақты пайдаланылған ресурстары бойынша есепті алу әдісін іске асырыңыз. Сұрауға жауап ретінде брокер дүкенге есепті беруі тиіс.

        <details>
        <summary>SaaS-қосымшаның нақты пайдаланылған ресурстары туралы есеп мысалы</summary>


        ```json
        {
            "batch_id": 35,
            "data": [
                {
                "kind": "vms",
                "type": "cb",
                "unit": "month",
                "price": 600.0,
                "value": 1.0,
                "plan_uuid": "2f070fe3-3e31-4482-bad4-a4d0c36bab31",
                "instance_uuid": "d1dff97c-df6c-45a7-95e1-b539a8d77721"
            },
            {
                "kind": "storage",
                "type": "cb",
                "unit": "GB-month",
                "price": 3.3,
                "value": 2.4474525451660156,
                "plan_uuid": "2f070fe3-3e31-4482-bad4-a4d0c36bab31",
                "instance_uuid": "d1dff97c-df6c-45a7-95e1-b539a8d77721"
            },
            {
                "kind": "vms",
                "type": "cb",
                "unit": "month",
                "price": 600.0,
                "value": 0.0,
                "plan_uuid": "354df2fa-5ec3-45e1-b99b-7d45840cf3df",
                "instance_uuid": "3910e993-63f0-4a90-95d7-5eea35785c29"
            },
            {
                "kind": "storage",
                "type": "cb",
                "unit": "GB-month",
                "price": 3.3,
                "value": 0.0,
                "plan_uuid": "354df2fa-5ec3-45e1-b99b-7d45840cf3df",
                "instance_uuid": "3910e993-63f0-4a90-95d7-5eea35785c29"
            },
            {
                "kind": "storage",
                "type": "cb",
                "unit": "GB-month",
                "price": 7.0,
                "value": 0.0,
                "plan_uuid": "d719f348-3497-4341-8465-a438bfcc2d96",
                "instance_uuid": "f10e67be-dfd7-4dcd-917c-4bfd3cd64ce2"
            }
            ]
        }
        ```

        Мұнда:

        * `batch_id` — брокер қалыптастырған есептің ID-і.
        * `kind` — тарифтік опцияның атауы. Сервис конфигурациясы файлында қолданылатын атауға сәйкес келуі тиіс.
        * `type` — сервис атауы. Ол сервис конфигурациясы файлының атауында көрсетілген `ИМЯ_СЕРВИСА` параметріне сәйкес келуі тиіс (`catalog_<ИМЯ_СЕРВИСА>.json`).
        * `unit` — опцияның өлшем бірлігі.
        * `price` — айына бір опция бірлігінің құны. Ол сервис конфигурациясы файлында көрсетілген нақты опцияның `plans.billing.options.cost` мәніне сәйкес келуі тиіс.
        * `value` — бір айда опцияның қанша бірлігі нақты пайдаланылғаны. Мәнді SaaS-қосымша қалыптастырады.
        * `plan_uuid` — тарифтік жоспардың ID-і.
        * `instance_uuid` — сервистің инстансының (тенанттың/аккаунттың) ID-і.

        
        </details>

    1. Сервистік менеджерде есеп өңделгені туралы брокерге хабарлау әдісін іске асырыңыз (есеп бойынша қаражатты есептен шығару орындалды немесе жоспарланған).

## 3. Сервис конфигурациясын брокерге жүктеңіз {params[anchor=saas_load_configuration_to_broker]}

1. Брокер бар директорияға өтіңіз.
1. Сервис конфигурациясы бар `catalog_<ИМЯ_СЕРВИСА>.json` файлын `resources` ішкі директориясына орналастырыңыз.
1. `resources/plan_mapping.json` файлында мыналарды көрсетіңіз:

   * `<ИМЯ_СЕРВИСА>` — сервис атауы.
   * `<ID_ПЛАНА>` — `catalog_<ИМЯ_СЕРВИСА>.json` файлында көрсетілген тарифтік жоспарлардың ID-лері.
   * `<SAAS_ID_ПЛАНА>` (`string` пішімі) — сервис жағындағы `<ID_ПЛАНА>` тарифтік жоспарларының ID-леріне сәйкес келетін тарифтік жоспарлардың ID-лері.

      ```json
      {
        "<ИМЯ_СЕРВИСА>": {
          "<ID_ПЛАНА>": <SAAS_ID_ПЛАНА>,
          "<ID_ПЛАНА>": <SAAS_ID_ПЛАНА>
        }
      }
      ```

   `plan_mapping.json` файлы мазмұнының мысалы:

   ```json
   {
     "VKT": {
       "0dc54b75-XXXX-89d5a47eef71": 1,
       "312b628e-XXXX-080ab4ca3acb": 2,
       "e2ae1588-XXXX-3f5081a799a9": 3,
       "b54e7247-XXXX-7a9dccc22e7b": 4
     }
   }
   ```

1. Брокер бар директорияда `.env.example` файлын `.env` деп қайта атаңыз.
1. `.env` файлында `BROKER_MODE` ішінде сервис атауын көрсетіңіз:

   ```json
   BROKER_MODE=<ИМЯ_СЕРВИСА>
   ```

## 4. (Опционалды) Брокерді жергілікті түрде тестілеңіз

1. Брокер директориясындағы `.env` файлында орта айнымалыларын сипаттаңыз:

   * `BROKER_PROVIDER_CLIENT_ID` — SaaS-қосымшаға қол жеткізуге арналған брокер атауы.
   * `BROKER_PROVIDER_SECRET` — брокердің SaaS-қосымшаға қол жеткізу паролі.
   * `BROKER_PROVIDER_URL` — SaaS-қосымша URL-і.
   * `BROKER_USERNAME` — брокермен сервистераралық өзара әрекеттесу үшін дүкен атауы.
   * `BROKER_PASSWORD` — брокермен сервистераралық өзара әрекеттесу үшін дүкен паролі.

1. Брокер директориясындағы `.env` файлында брокердің ДБ-сына қол жеткізуге арналған айнымалылардың мәндерін көрсетіңіз.
1. Python кітапханаларын келесі пәрменді орындап орнатыңыз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   pip install -r requirements/prod.txt
   ```

   
   
   </tabpanel>
   </tabs>

1. Келесі пәрменді орындап брокерді іске қосыңыз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   gunicorn app.main:app --log-file - --workers ${UVICORN_WORKERS:-1} --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:${BROKER_PORT:-8000} --timeout ${WORKER_TIMEOUT:-90}
   ```

   
   
   </tabpanel>
   </tabs>

   Брокерді іске қосу пәрменіне жауап мысалы:

   ```console
   INFO:     Started server process [34934]
   INFO:     Waiting for application startup.
   INFO:     Application startup complete.
   INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
   ```

1. Брокер орнатылғаннан кейін браузерде [http://0.0.0.0:8000/docs](http://0.0.0.0:8000/docs) бетін ашыңыз.

   Бұл бетте Swagger редакторындағы брокер API-інің сипаттамасы бар.

1. API сұрауларын келесі параметрлерді пайдаланып орындаңыз:

   * VK OSB протоколының `x-broker-api-version` нұсқасының мәні (мысалы, `"0.1"`).
   * `.env` файлындағы `BROKER_USERNAME` мәні.
   * `.env` файлындағы `BROKER_PASSWORD` мәні.

## 5. Брокер бар образды ортада орналастырыңыз

Образды жинау үшін брокер қалыбының директориясындағы `Dockerfile` файлын пайдаланыңыз.

<warn>



Marketplace брокермен және SaaS-қосымшамен өзара әрекеттесе алуы үшін брокер тәулік бойы қолжетімді болуы тиіс.

</warn>

## 6. Брокерді тіркеңіз

[marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта мыналарды көрсетіңіз:

* Компания туралы ақпарат:

  * компания атауы,
  * байланыс тұлғасы,
  * телефон.

* Сервис инстанстарын жасау кезінде қателер туралы хабарламалар келіп тұратын пайдаланушының электрондық поштасы.
* Кестеде келтірілген брокер параметрлері.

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
<th class="tableblock halign-left valign-top">Пішімі</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Брокер атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дүкеннен сұраулар жіберілетін URL</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Брокер сипаттамасы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`osb_version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK OSB протоколының нұсқасы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`username`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Брокермен сервистераралық өзара әрекеттесу үшін дүкен атауы.

<err>



Брокер директориясындағы `.env` файлындағы `BROKER_USERNAME` орта айнымалысының мәнімен сәйкес келуі тиіс

</err></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Брокермен сервистераралық өзара әрекеттесу үшін дүкен паролі.

<err>



Брокер директориясындағы `.env` файлындағы `BROKER_PASSWORD` орта айнымалысының мәнімен сәйкес келуі тиіс

</err></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Брокер тіркелгеннен кейін SaaS-қосымша дүкеннің тестілік namespace-інде қолжетімді болады. Дүкеннің ашық namespace-інде сервис тек жарияланғаннан кейін ғана қолжетімді болады.

## 7. Дүкенде сервисті тестілеңіз {params[anchor=saas_test_marketplace]}

Сервистің VK Cloud ішінде қалай жұмыс істейтінін тексеру үшін оны дүкеннің тестілік namespace-інде тестілеңіз:

1. Сервисті тестілеу үшін берілетін бонустарды алу мақсатында [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Қаражат VK Cloud ішіндегі жобаңыздың бонустық шотына есептеледі.
1. Егер сервис конфигурациясында көрсетілген тестілік namespace-терге қолжетімділігіңіз болмаса, [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта мыналарды көрсетіңіз:

   * Сервис конфигурациясының [JSON-файлындағы](../../reference/saas-apps-reference/saas-param) `metadata` параметрінде берілген Marketplace-тің тестілік namespace атаулары.
   * Marketplace-тің тестілік namespace-теріне қолжетімділік қажет пайдаланушының электрондық поштасы.




1. [Өтіңіз](https://kz.cloud.vk.kz/app/services/marketplace) VK Cloud жеке кабинетінің **Қолданбалар дүкені** бөліміне.
1. **Барлық шешімдер** батырмасын басыңыз.
1. Қызметіңіздің карточкасын басып, **Тарифтік жоспарлар** қойындысына өтіңіз.
1. Әр тарифтік жоспардың конфигурациялау шебері дұрыс көрсетілетініне көз жеткізіңіз.
1. Сервисті қосыңыз.
1. Сервис инстансын жаңартыңыз:

   1. Ағымдағы тарифтік жоспардың тарифтік опцияларының мәндерін өзгертіңіз.
   1. Жаңа тарифтік жоспарға өтіңіз.

1. Сервистің негізгі пайдаланушы сценарийлерін тексеріңіз.
1. [Жойыңыз](/kz/applications-and-services/marketplace/instructions/pr-instance-manage#udalenie_instansa_servisa) сервис инстансын.


1. Қажет болса, сервис конфигурациясына өзгерістер енгізіңіз:

   1. Брокер бар директорияның `resources` ішкі директориясына өтіңіз.
   1. `catalog_<ИМЯ_СЕРВИСА>.json` және `plan_mapping.json` файлдарын өңдеңіз.
   1. Тестілеуді тағы бір рет қайталаңыз.

1. Егер тестілеу мен жөндеу уақытына сервис конфигурациясында құнның тестілік мәндерін көрсеткен болсаңыз, `catalog_<ИМЯ_СЕРВИСА>.json` файлын өңдеп, онда нақты мәндерді көрсетіңіз.

## 8. Сервисті жариялаңыз {params[anchor=saas_publish_service]}

[marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта сервис ID-ін және оның ревизиясын көрсетіңіз.

Сервис конфигурациясына модерация жүргізіледі. Осыдан кейін сервис дүкенде жарияланады.

Жарияланатын сервис ревизиясы дүкеннің тестілік namespace-інен `metadata` параметрінде көрсетілген [сервис конфигурациясының JSON-файлындағы](../../reference/saas-apps-reference/saas-param) ашық namespace-ке ауыстырылады. Сервис осы ашық namespace-ке қолжетімділігі бар барлық пайдаланушыларға қолжетімді болады.

<warn>



Ашық namespace-терде тек соңғы жарияланған сервис ревизиясы ғана қолжетімді.

</warn>
