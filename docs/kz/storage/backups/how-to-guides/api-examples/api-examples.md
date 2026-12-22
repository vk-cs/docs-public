# API қолдану мысалдары {params[number=1;position=prefix;anchor=backup-api-examples]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Төменде VK Cloud қызметінің [API Karboii](../../../../tools-for-using-services/api/api-spec/backup-api#api-spec-karboii) қолдану мысалдары келтірілген.

Келтірілген мысалдарды орындау үшін:

1. [Белсендірілгеніне](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable) API арқылы қолжетімділік көз жеткізіңіз.
1. [Рұқсат токенін алыңыз](../../../../tools-for-using-services/api/rest-api/case-keystone-token#rest-api-keystone-token) `X-Subject-Token`.
1. Karboii қызметі үшін [эндпоинтті анықтаңыз](../../../../tools-for-using-services/api/rest-api/endpoints#rest-api-endpoints).

Сұрау мысалдарында мыналар қолданылады:

- эндпоинт:

  ```console
  https://mcs.mail.ru/infra/karboii/v1
  ```

- токен:

  ```console
  gBkZhRqVNHSuSAJBI6duyXXXX
  ```
- виртуалды машина:

  ```console
  +-----------------------------+-----------------------------------------------------------+
  | Field                       | Value                                                     |
  +-----------------------------+-----------------------------------------------------------+
  | id                          | 8f1ba150-XXXX-4ae4-9693-d18844b30d19                      |
  | name                        | Example_CentOS_STD2-2-4                             |
  | project_id                  | b5b7ffd4ef0547e5b222f44555dfXXXX                          |
  | status                      | ACTIVE                                                    |
  +-----------------------------+-----------------------------------------------------------+
  ```

## Жасалған сақтық көшірме жоспарларының тізімін алу {params[number=1.1;position=prefix;anchor=backup-api-examples-get-plan]}

Сұрау мысалы:

```console
curl -X GET \
-H "Accept: application/json" \
-H "X-Auth-Token: <ТОКЕН_МӘНІ>" \
https://mcs.mail.ru/infra/karboii/v1/${OS_PROJECT_ID}/plans
```

<details>
<summary>Жауап мысалы</summary>


```json
{
    "plans": [{
            "full_day": null,
            "id": "811bf3ff-24fa-405a-XXXX-be9172d3b13f",
            "name": "Backup_plan_19.05.2023",
            "project_id": "b5b7ffd4ef0547e5b222f44555dfXXXX",
            "provider_id": "37997f75-0637-XXXX-bf7e-49ff2ff11fa5",
            "resources": [{
                    "id": "6ed263c6-3066-XXXX-a8e1-140278a4XXXX",
                    "name": "example-instance",
                    "type": "OS::Nova::Server"
                }
            ],
            "retention_type": "max_backups",
            "status": "running"
        }
    ]
}
```
</details>

## ВМ үшін жаңа сақтық көшірме жоспарын жасау {params[number=1.2;position=prefix;anchor=backup-api-examples-create-plan]}

Сақтық көшірме жоспарын жасау үшін:

1. Сақтық көшірме жасауды қамтамасыз ететін қызметтің [идентификаторын алыңыз](#backup-api-examples-get-provider-id) (`provider_id`).
1. Сақтық көшірме жоспарының негізгі баптауларын белгілейтін `plan` нысанын [жасаңыз](#backup-api-examples-post-plan).
1. Сақтық көшірмелерді іске қосу кестесін белгілейтін [триггер жасаңыз](#backup-api-examples-post-trigger).

### 1. Провайдер идентификаторын алу {params[number=1.2.1;position=prefix;anchor=backup-api-examples-get-provider-id]}

Сұрау мысалы:

```console
curl -X GET \
    -H "Accept: application/json" \
    -H "X-Auth-Token: <ТОКЕН_МӘНІ>" \
    https://mcs.mail.ru/infra/karboii/v1/${OS_PROJECT_ID}/providers
```

<details>
<summary>Жауап мысалы</summary>


```json
{
    "providers": [{
            "id": "37997f75-0637-XXXX-bf7e-49ff2ff11fa5",
            "name": "OS::Nova"
        }, {
            "id": "7ab9410c-edda-XXXX-a51a-1bb806666cb3",
            "name": "OS::Trove"
        }
    ]
}
```
</details>

### 2. Сақтық көшірме жоспарын жасау {params[number=1.2.2;position=prefix;anchor=backup-api-examples-post-plan]}

`provider_id` = `37997f75-0637-XXXX-bf7e-49ff2ff11fa5` қолданылады, өйткені жоспар дерекқор инстансы үшін емес, виртуалды машина үшін жасалады.

Сұрау мысалы:

```console
curl -X POST \
    -H "Accept: application/json" \
    -H "Content-type: application/json" \
    -H "X-Auth-Token: <ТОКЕН_МӘНІ>" \
    -d '{
      "plan": {
        "name": "example-plan",
        "resources": [
          {
            "id": "8f1ba150-XXXX-4ae4-9693-d18844b30d19",
            "type": "OS::Nova::Server",
            "name": "Example_CentOS_STD2-2-4"
          }
        ],
        "provider_id": "37997f75-0637-XXXX-bf7e-49ff2ff11fa5",
        "full_day": null,
        "retention_type": "max_backups"
      }
    }' \
        https://mcs.mail.ru/infra/karboii/v1/${OS_PROJECT_ID}/plans
```

<details>
<summary>Жауап мысалы</summary>


```json
{
    "plan": {
        "full_day": null,
        "id": "17f09168-62c3-419b-XXXX-8889aac8fb0f",
        "name": "example-plan",
        "project_id": "b5b7ffd4ef0547e5b222f44555dfXXXX",
        "provider_id": "37997f75-0637-XXXX-bf7e-49ff2ff11fa5",
        "resources": [{
                "id": "8f1ba150-XXXX-4ae4-9693-d18844b30d19",
                "name": "Example_CentOS_STD2-2-4",
                "type": "OS::Nova::Server"
            }
        ],
        "retention_type": "max_backups",
        "status": "running"
    }
}
```
</details>

### 3. Триггер жасау {params[number=1.2.3;position=prefix;anchor=backup-api-examples-post-trigger]}

Сұрау мысалы:

```console
curl -s -X POST \
    -H "Accept: application/json" \
    -H "Content-type: application/json" \
    -H "X-Auth-Token: <ТОКЕН_МӘНІ>" \
    -d '{
      "trigger_info": {
        "name": "example-plan",
        "plan_id": "17f09168-62c3-419b-XXXX-8889aac8fb0f",
        "properties": {
          "pattern": "3 3 * * 2",
          "max_backups": 20,
          "next_time": 0
        }
      }
    }' \
    https://mcs.mail.ru/infra/karboii/v1/${OS_PROJECT_ID}/triggers
```

<details>
<summary>Жауап мысалы</summary>


```json
{
    "trigger_info": {
        "id": "6d398d13-XXXX-41d5-bf9b-5ce6f0b1fb50",
        "name": "example-plan",
        "plan_id": "17f09168-62c3-419b-XXXX-8889aac8fb0f",
        "project_id": "b5b7ffd4ef0547e5b222f44555dfXXXX",
        "properties": {
            "max_backups": 10,
            "next_time": 1684810980,
            "pattern": "3 3 * * 2"
        }
    }
}
```
</details>