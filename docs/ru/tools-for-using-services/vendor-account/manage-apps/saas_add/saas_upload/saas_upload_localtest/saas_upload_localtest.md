# Локальное тестирование брокера {params[number=1;position=prefix;anchor=saas_upload_localtest]}

Протестируйте брокер локально.

Чтобы локально протестировать брокер, разработанный на основе шаблона, выполните следующие действия:

1. В файле `.env` в директории брокера опишите переменные окружения:

   * `BROKER_PROVIDER_CLIENT_ID` — имя брокера для доступа к SaaS-приложению.
   * `BROKER_PROVIDER_SECRET` — пароль для доступа брокера к SaaS-приложению.
   * `BROKER_PROVIDER_URL` — URL SaaS-приложения.
   * `BROKER_USERNAME` — имя магазина для межсервисного взаимодействия c брокером.
   * `BROKER_PASSWORD` — пароль магазина для межсервисного взаимодействия с брокером.

   <err>

   

   Значение переменной `BROKER_USERNAME` должно совпадать со значением `username`, значение `BROKER_PASSWORD` — с `password`, указанными в заявке о регистрации брокера.

   

   </err>
1. В файле `.env` в директории брокера укажите значения переменных для доступа к БД брокера.
1. Чтобы установить Python-библиотеки, выполните команду:

   ```console
   $ pip install -r requirements/prod.txt
   ```

1. Чтобы запустить брокер, выполните команду:

   ```console
   $ gunicorn app.main:app --log-file - --workers ${UVICORN_WORKERS:-1} --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:${BROKER_PORT:-8000} --timeout ${WORKER_TIMEOUT:-90}
   ```

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Пример ответа на команду запуска брокера</div>
   <div class="pp-caption-block__content">

   ```console
   INFO:     Started server process [34934]
   INFO:     Waiting for application startup.
   INFO:     Application startup complete.
   INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
   ```
   
   </div>
   </div>

   После установки брокера по адресу `http://0.0.0.0:8000/docs` будет доступен API в редакторе swagger UI ([рисунок 1](#pic_saas_swagger_broker), [рисунок 2](#pic_saas_swagger_resourceusage)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_saas_swagger_broker" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/SaaS_swagger_broker.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 1 — Пример API swagger UI</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_saas_swagger_resourceusage" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/SaaS_swagger_resourceusage.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Рисунок 2 — Пример API swagger UI, содержащий запросы для постоплатных тарифных опций</div>
   </div>
1. Выполните запросы, описанные в API swagger UI.

   В запросах используйте:

   * Значение версии протокола VK OSB `x-broker-api-version` (например, `"0.1"`).
   * Значение `BROKER_USERNAME` из файла `.env`.
   * Значение `BROKER_PASSWORD` из файла `.env`.

