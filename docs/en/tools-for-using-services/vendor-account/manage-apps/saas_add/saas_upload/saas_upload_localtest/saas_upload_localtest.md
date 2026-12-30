# Local testing of the broker {params[number=1;position=prefix;anchor=saas_upload_localtest]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Test the broker locally.

To test the broker developed from the template locally, follow these steps:

1. In the `.env` file in the broker directory, describe the environment variables:

   * `BROKER_PROVIDER_CLIENT_ID` — the broker name used to access the SaaS application.
   * `BROKER_PROVIDER_SECRET` — the password used by the broker to access the SaaS application.
   * `BROKER_PROVIDER_URL` — the URL of the SaaS application.
   * `BROKER_USERNAME` — the store name used for service-to-service interaction with the broker.
   * `BROKER_PASSWORD` — the store password used for service-to-service interaction with the broker.

   <err>

   

   The value of the `BROKER_USERNAME` variable must match the `username` value, and the `BROKER_PASSWORD` value must match the `password` specified in the broker registration request.

   

   </err>
1. In the `.env` file in the broker directory, specify the values of the variables for accessing the broker's database.
1. To install the Python libraries, run the command:

   ```console
   $ pip install -r requirements/prod.txt
   ```

1. To start the broker, run the command:

   ```console
   $ gunicorn app.main:app --log-file - --workers ${UVICORN_WORKERS:-1} --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:${BROKER_PORT:-8000} --timeout ${WORKER_TIMEOUT:-90}
   ```

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Example of the response to the broker startup command</div>
   <div class="pp-caption-block__content">

   ```console
   INFO:     Started server process [34934]
   INFO:     Waiting for application startup.
   INFO:     Application startup complete.
   INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
   ```
   
   </div>
   </div>

   After the broker is installed, the API will be available in the swagger UI editor at `http://0.0.0.0:8000/docs` ([figure 1](#pic_saas_swagger_broker), [figure 2](#pic_saas_swagger_resourceusage)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_saas_swagger_broker" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/SaaS_swagger_broker.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 1 — Example of the swagger UI API</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_saas_swagger_resourceusage" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/SaaS_swagger_resourceusage.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Figure 2 — Example of the swagger UI API containing requests for postpaid billing options</div>
   </div>
1. Execute the requests described in the swagger UI API.

   In the requests, use:

   * The value of the VK OSB protocol version `x-broker-api-version` (for example, `"0.1"`).
   * The `BROKER_USERNAME` value from the `.env` file.
   * The `BROKER_PASSWORD` value from the `.env` file.