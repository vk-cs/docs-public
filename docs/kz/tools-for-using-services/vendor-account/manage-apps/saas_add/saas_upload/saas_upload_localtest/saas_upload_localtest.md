# Брокерді жергілікті тестілеу {params[number=1;position=prefix;anchor=saas_upload_localtest]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Брокерді жергілікті тестілеңіз.

Үлгі негізінде әзірленген брокерді жергілікті тестілеу үшін мына әрекеттерді орындаңыз:

1. Брокер каталогындағы `.env` файлында орта айнымалыларын сипаттаңыз:

   * `BROKER_PROVIDER_CLIENT_ID` — SaaS-қосымшаға кіру үшін брокердің аты.
   * `BROKER_PROVIDER_SECRET` — брокердің SaaS-қосымшаға кіру құпиясөзі.
   * `BROKER_PROVIDER_URL` — SaaS-қосымшаның URL мекенжайы.
   * `BROKER_USERNAME` — брокермен қызметаралық өзара әрекеттесу үшін дүкеннің аты.
   * `BROKER_PASSWORD` — брокермен қызметаралық өзара әрекеттесу үшін дүкеннің құпиясөзі.

   <err>

   

   `BROKER_USERNAME` айнымалосының мәні `username` мәніне, ал `BROKER_PASSWORD` мәні — брокерді тіркеу туралы өтініште көрсетілген `password` мәніне сәйкес болуы тиіс.

   

   </err>
1. Брокер каталогындағы `.env` файлында брокердің БД-на кіру үшін айнымалылардың мәндерін көрсетіңіз.
1. Python-жинақтарды орнату үшін команданы орындаңыз:

   ```console
   $ pip install -r requirements/prod.txt
   ```

1. Брокерді іске қосу үшін команданы орындаңыз:

   ```console
   $ gunicorn app.main:app --log-file - --workers ${UVICORN_WORKERS:-1} --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:${BROKER_PORT:-8000} --timeout ${WORKER_TIMEOUT:-90}
   ```

   <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
   <div class="pp-caption pp-caption--left pp-caption--above">Брокерді іске қосу командасына жауап мысалы</div>
   <div class="pp-caption-block__content">

   ```console
   INFO:     Started server process [34934]
   INFO:     Waiting for application startup.
   INFO:     Application startup complete.
   INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
   ```
   
   </div>
   </div>

   Брокер орнатылғаннан кейін `http://0.0.0.0:8000/docs` мекенжайы бойынша swagger UI редакторында API қолжетімді болады ([сурет 1](#pic_saas_swagger_broker), [сурет 2](#pic_saas_swagger_resourceusage)).

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_saas_swagger_broker" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/SaaS_swagger_broker.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 1 — swagger UI API мысалы</div>
   </div>

   <div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
   <div id="pic_saas_swagger_resourceusage" class="pp-caption-block__anchor"></div>
   <div class="pp-caption-block__content">

   ![pic1](../../../assets/SaaS_swagger_resourceusage.png)
   
   </div>
   <div class="pp-caption pp-caption--center pp-caption--under">Сурет 2 — постаплатtarifi опцияларына арналған сұраулары бар swagger UI API мысалы</div>
   </div>
1. swagger UI API-нде сипатталған сұрауларды орындаңыз.

   Сұрауларда мыналарды пайдаланыңыз:

   * VK OSB хаттамасының `x-broker-api-version` нұсқасының мәні (мысалы, `"0.1"`).
   * `.env` файлынан алынған `BROKER_USERNAME` мәні.
   * `.env` файлынан алынған `BROKER_PASSWORD` мәні.