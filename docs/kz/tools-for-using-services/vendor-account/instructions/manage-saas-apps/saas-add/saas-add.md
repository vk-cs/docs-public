


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Marketplace сервисі мен SaaS-қосымшасы бір-бірімен [SaaS-брокер](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_vendor_index_type_services) арқылы VK OSB хаттамасы бойынша өзара әрекеттеседі. Хаттаманы VK Cloud платформасы ұсынады.

SaaS-брокерге қойылатын талаптар:

* Брокер сервис инстанстарының өмірлік циклін сипаттайтын әдістерді іске асыруы керек. Әдістер схемада көрсетілген.

    <details>
    <summary>Брокердің дүкенмен және SaaS-қосымшасымен өзара әрекеттесу схемасы</summary>


    <img src="../assets/SaaS_broker.png" alt="" class="pp-img--align-left pp-img-noBorder" />

    
    </details>

* Брокерде сенімді сертификаттау орталығы берген сертификатпен қауіпсіз HTTPS хаттамасы бойынша аутентификация теңшелген болуы керек.

    <err>

    

    Өзін-өзі қол қойған сертификаттарды пайдалануға тыйым салынады.

    

    </err>

SaaS-қосымшасының жеткізушісі SaaS-брокерді толығымен өз бетінше немесе VK Cloud платформасы ұсынатын үлгі негізінде әзірлейді. Үлгіде дүкен мен брокер арасындағы өзара әрекеттесу бұрыннан іске асырылған. Оны нақты SaaS-қосымшасымен брокердің өзара әрекеттесуін сипаттаумен толықтыру қажет. Үлгі [FastAPI](https://fastapi.tiangolo.com/tutorial/first-steps) фреймворкі негізінде Python тілінде әзірленген.

Бұл нұсқаулық VK Cloud үлгісі негізінде SaaS-брокерді әзірлеу жағдайына арналған.

## Дайындық қадамдар {params[anchor=preparatory_steps]}

1. [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта сұраңыз:
   * VK OSB хаттамасын;
   * SaaS-брокерді әзірлеуге арналған үлгіні;
   * Marketplace тесттік және ашық кеңістіктерінің атауларын және оларға кіру мүмкіндігін.

1. [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына кемінде 62 × 62 пиксель өлшеміндегі SVG форматындағы иконка салынған хат жіберіңіз. Иконкасы бар файлдың өлшемі 1 МБ-тан аспауы керек.

   Сервис иконкасы сервис карточкасында көрсетіледі:

   * Дүкен каталогында.
   * Сервис бетіндегі **Сервис сипаттамасы** қойындысында.

   Жауап хатта [JSON сервис конфигурация файлында](../../../reference/saas-apps-reference/saas-param) көрсетілетін иконканың URL мекенжайы жіберіледі.

1. VK Cloud-те [тіркеліңіз](/kz/intro/onboarding/account). Дүкенде қосымшаны тестілеу үшін VK Cloud тіркелгісі қажет.

## 1. Сервис конфигурациясын сипаттаңыз (тарифтік жоспарлар, опциялар) {params[anchor=service_config]}

1. `catalog_<СЕРВИС_АТАУЫ>.json` файлын жасаңыз.
1. JSON-файлда келесі құрылымды пайдалана отырып, сервис конфигурациясын сипаттаңыз:

    
    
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

1. Сервисіңіздің API-мен өзара әрекеттесуге арналған клиентті әзірлеңіз.
1. Брокер мен сервис арасындағы өзара әрекеттесуді сипаттайтын сервис-менеджерді әзірлеңіз. Ол үшін келесі әдістерді іске асырыңыз:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 25%;">
   <col style="width: 75%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Әдіс</th>
   <th class="tableblock halign-left valign-top">Кіріс деректер</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тенанттың немесе аккаунттың жасалуы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * Сервиске қосылу кезінде дүкен жасайтын сервис инстансының OSB ID-сі. SaaS-қосымшасы сервис инстансының ID-сін құруы үшін OSB ID SaaS-қосымшасына беріледі. Сервис инстансының ID-сі кестеде төменде сипатталған әдістерде пайдаланылады.
   * Тарифтік жоспардың ID-сі.
   * Сервис конфигурациясының JSON-файлында [plans.schemas.service_instance.create](../../../reference/saas-apps-reference/schemas-section) бөлімінде сипатталған жоспардың тарифтік опциялары.
   * (Қалау бойынша) Пайдаланушы туралы ақпаратты қамтитын контекст: электрондық пошта, [жобаның бірегей идентификаторы (PID)](/kz/tools-for-using-services/account/instructions/project-settings/manage#project-pid-view)</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тенанттың немесе аккаунттың жаңартылуы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * Сервис инстансының ID-сі.
   * Тарифтік жоспардың ID-сі.
   * Сервис конфигурациясының JSON-файлында [plans.schemas.service_instance.update](../../../reference/saas-apps-reference/schemas-section) бөлімінде сипатталған жоспардың тарифтік опциялары</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тенанттың немесе аккаунттың алынуы және жойылуы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансының ID-сі</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сервис привязкаларын (bindings) жасау</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * Сервис инстансының ID-сі.
   * Сервис конфигурациясының JSON-файлында [plans.schemas.service_binding.create](../../../reference/saas-apps-reference/schemas-section) бөлімінде сипатталған сервис привязкаларының параметрлері.
   * (Қалау бойынша) Пайдаланушы туралы ақпаратты қамтитын контекст: электрондық пошта, [жобаның бірегей идентификаторы (PID)](/kz/tools-for-using-services/account/instructions/project-settings/manage#project-pid-view)</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Сервис привязкаларын алу және жою</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * Сервис инстансының ID-сі.
   * Сервис привязкасының ID-сі</p></td>
   </tr>
   </tbody>
   </table>

1. Клиентті сервис-менеджерге интеграциялаңыз.
1. Брокерде аутентификацияны теңшеңіз.

1. SaaS-қосымшасында постапайттық тарифтік опциялар бар болса және олар бойынша метрикалар [pull-модель](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_pull) бойынша жиналса, қосымша әрекеттерді орындаңыз:

    1. Сервис-менеджерде SaaS-қосымшасының іс жүзінде пайдаланылған ресурстары бойынша есеп алудың әдісін іске асырыңыз. Сұрауға жауап ретінде брокер дүкенге есепті беруі керек.

        <details>
        <summary>SaaS-қосымшасының іс жүзінде пайдаланылған ресурстары бойынша есеп мысалы</summary>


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

        * `batch_id` — брокер жасаған есептің ID-сі.
        * `kind` — тарифтік опцияның атауы. Сервис конфигурациясы файлында пайдаланылатын атауға сәйкес болуы керек.
        * `type` — сервис атауы. Сервис конфигурациясы файлының атауында (`catalog_<СЕРВИС_АТАУЫ>.json`) көрсетілген `СЕРВИС_АТАУЫ` параметріне сәйкес болуы керек.
        * `unit` — опцияның өлшем бірлігі.
        * `price` — опция бірлігінің айлық құны. Сервис конфигурациясы файлында көрсетілген нақты опцияның `plans.billing.options.cost` мәніне сәйкес болуы керек.
        * `value` — айында іс жүзінде қанша опция бірлігі пайдаланылғаны. Мәнді SaaS-қосымшасы құрады.
        * `plan_uuid` — тарифтік жоспардың ID-сі.
        * `instance_uuid` — сервис инстансының (тенанттың/аккаунттың) ID-сі.

        
        </details>

    1. Сервис-менеджерде брокерге есеп өңделгені туралы (есеп бойынша ақша алынды немесе жоспарланды) хабарлайтын әдісті іске асырыңыз.

## 3. Сервис конфигурациясын брокерге жүктеңіз {params[anchor=saas_load_configuration_to_broker]}

1. Брокер орналасқан директорияға өтіңіз.
1. Сервис конфигурациясы бар `catalog_<СЕРВИС_АТАУЫ>.json` файлын `resources` ішкі директориясына қойыңыз.
1. `resources/plan_mapping.json` файлында көрсетіңіз:

   * `<СЕРВИС_АТАУЫ>` — сервис атауы.
   * `<ЖОСПАР_ID>` — `catalog_<СЕРВИС_АТАУЫ>.json` файлында көрсетілген тарифтік жоспарлардың ID-сі.
   * `<SAAS_ЖОСПАР_ID>` (формат `string`) — `<ЖОСПАР_ID>` тарифтік жоспарларының ID-сіне сәйкес келетін сервис жағындағы тарифтік жоспарлардың ID-сі.

      ```json
      {
        "<СЕРВИС_АТАУЫ>": {
          "<ЖОСПАР_ID>": <SAAS_ЖОСПАР_ID>,
          "<ЖОСПАР_ID>": <SAAS_ЖОСПАР_ID>
        }
      }
      ```

   `plan_mapping.json` файлының мазмұны мысалы:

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

1. Брокер орналасқан директорияда `.env.example` файлының атауын `.env` етіп өзгертіңіз.
1. `.env` файлында сервис атауын `BROKER_MODE` ішінде көрсетіңіз:

   ```json
   BROKER_MODE=<СЕРВИС_АТАУЫ>
   ```

## 4. (Қалау бойынша) Брокерді жергілікті тестілеңіз

1. Брокер орналасқан директориядағы `.env` файлында орта айнымалыларын сипаттаңыз:

   * `BROKER_PROVIDER_CLIENT_ID` — SaaS-қосымшасына кіру үшін брокердің атауы.
   * `BROKER_PROVIDER_SECRET` — брокердің SaaS-қосымшасына кіру паролі.
   * `BROKER_PROVIDER_URL` — SaaS-қосымшасының URL мекенжайы.
   * `BROKER_USERNAME` — брокермен сервисаралық өзара әрекеттесу үшін дүкеннің атауы.
   * `BROKER_PASSWORD` — брокермен сервисаралық өзара әрекеттесу үшін дүкеннің паролі.

1. Брокер орналасқан директориядағы `.env` файлында брокердің БД-на кіру үшін айнымалылардың мәндерін көрсетіңіз.
1. Python-кітапханаларын орнатыңыз, команданы орындай отырып:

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

1. Брокерді іске қосыңыз, команданы орындай отырып:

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

   Брокерді іске қосу командасына жауап мысалы:

   ```console
   INFO:     Started server process [34934]
   INFO:     Waiting for application startup.
   INFO:     Application startup complete.
   INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
   ```

1. Брокерді орнатқаннан кейін браузерде [http://0.0.0.0:8000/docs](http://0.0.0.0:8000/docs) бетін ашыңыз.

   Бетте Swagger редакторындағы брокердің API сипаттамасы бар.

1. Келесі параметрлерді пайдалана отырып, API сұрауларын орындаңыз:

   * VK OSB хаттамасының нұсқасы мәні `x-broker-api-version` (мысалы, `"0.1"`).
   * `.env` файлындағы `BROKER_USERNAME` мәні.
   * `.env` файлындағы `BROKER_PASSWORD` мәні.

## 5. Брокер бар образды ортаға орналастырыңыз

Образды жинау үшін брокер үлгісінің директориясындағы `Dockerfile` файлын пайдаланыңыз.

<warn>



Marketplace брокермен және SaaS-қосымшасымен өзара әрекеттесе алуы үшін брокер тәулік бойы қолжетімді болуы керек.

</warn>

## 6. Брокерді тіркеп қойыңыз

[marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта көрсетіңіз:

* Компания туралы ақпарат:

  * компания атауы,
  * контактілі тұлға,
  * телефон.

* Сервис инстанстарын жасау кезінде қателіктер туралы хабарламалар келетін пайдаланушының электрондық поштасы.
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
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Брокердің атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дүкеннен сұраулар жіберілетін URL мекенжайы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Брокердің сипаттамасы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`osb_version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK OSB хаттамасының нұсқасы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`username`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Брокермен сервисаралық өзара әрекеттесу үшін дүкеннің атауы.

<err>



Брокер директориясындағы `.env` файлындағы `BROKER_USERNAME` орта айнымалысының мәніне сәйкес болуы керек

</err></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Брокермен сервисаралық өзара әрекеттесу үшін дүкеннің паролі.

<err>



Брокер директориясындағы `.env` файлындағы `BROKER_PASSWORD` орта айнымалысының мәніне сәйкес болуы керек

</err></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Брокер тіркелгеннен кейін SaaS-қосымшасы дүкеннің тесттік кеңістігінде қолжетімді болады. Дүкеннің ашық кеңістігінде сервис жарияланғаннан кейін ғана қолжетімді болады.

## 7. Сервисді дүкенде тестілеңіз {params[anchor=saas_test_marketplace]}

Сервисдің VK Cloud-те қалай жұмыс істейтінін тексеру үшін оны дүкеннің тесттік кеңістігінде тестілеңіз:

1. Сервисді тестілеуге грант алу үшін [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Қаражат VK Cloud-тегі жобаның бонусдық шотына есептеледі.
1. Сервис конфигурациясында көрсетілген тесттік кеңістіктерге кіру мүмкіндігіңіз болмаса, [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта көрсетіңіз:

   * [JSON сервис конфигурация файлында](../../../reference/saas-apps-reference/saas-param) `metadata` параметрінде көрсетілген Marketplace тесттік кеңістіктерінің атаулары.
   * Marketplace тесттік кеңістіктеріне кіру қажет болатын пайдаланушының электрондық поштасы.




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

   1. Брокер орналасқан директорияның `resources` ішкі директориясына өтіңіз.
   1. `catalog_<СЕРВИС_АТАУЫ>.json` және `plan_mapping.json` файлдарын өңдеңіз.
   1. Тестілеуді тағы бір рет қайталаңыз.

1. Егер тестілеу және отладка кезеңіне сервис конфигурациясында құнның тесттік мәндерін көрсеткен болсаңыз, `catalog_<СЕРВИС_АТАУЫ>.json` файлын өңдеп, оған нақты мәндерді көрсетіңіз.

## 8. Сервисді жариялаңыз {params[anchor=saas_publish_service]}

[marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Хатта сервис ID-сін және оның ревизиясын көрсетіңіз.

Сервис конфигурациясының модерациясы өткізіледі. Осыдан кейін сервис дүкенде жарияланады.

Жарияланатын сервис ревизиясы дүкеннің тесттік кеңістігінен [JSON сервис конфигурация файлында](../../../reference/saas-apps-reference/saas-param) `metadata` параметрінде көрсетілген ашық кеңістікке ауысады. Сервис осы ашық кеңістікке кіру мүмкіндігі бар барлық пайдаланушыларға қолжетімді болады.

<warn>



Ашық кеңістіктерде сервисдің соңғы жарияланған ревизиясы ғана қолжетімді.

</warn>