# Preview бөлімі {params[number=1;position=prefix;anchor=saas_preview]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`preview` бөлімі тарифтік жоспарлар матрицасында қандай тарифтік опциялар көрсетілетінін анықтайды (көбірек білу — [Тарифтік жоспарлар матрицасы](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) бөлімінде).

Матрицада `plans` бөлімінде көрсетілген барлық тарифтік жоспарлар және `preview` бөлімінде көрсетілген тарифтік опциялар көрсетіледі.

`preview` бөлімінде тарифтік опцияларды келесі құрылым бойынша тізіңіз:

```json
"preview": {
        "parameters": [
          {
            "name": "<OPTION>"
          },
          ...
        ]
      }
```

Мұнда:

* `parameters` бөлімі — тарифтік жоспарлар матрицасы үшін тарифтік опцияларды анықтайды. Бос болуы мүмкін.
* `<OPTION>` — JSON-файлдағы тарифтік опцияның атауы.

<warn>



Матрицада тарифтік опциялар осы опциялардың `description` параметріне берілген атаулармен көрсетіледі.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`preview` бөлімін толтыру мысалы</div>
<div class="pp-caption-block__content">

```json
"preview": {
        "parameters": [
          {
            "name": "vms" // JSON-файлдағы тарифтік опцияның атауы
          },
          {
            "name": "servers"
          },
          {
            "name": "storage"
          }
        ]
      }
```

</div>
</div>