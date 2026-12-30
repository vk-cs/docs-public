# Секция preview {params[number=1;position=prefix;anchor=saas_preview]}

Секция `preview` определяет, какие тарифные опции будут отображаться в матрице тарифных планов (подробнее — в разделе [Матрица тарифных планов](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix)).

В матрице будут отображаться все тарифные планы, указанные в секции `plans`, и тарифные опции, указанные в секции `preview`.

В секции `preview` перечислите тарифные опции по следующей структуре:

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

Здесь:

* Секция `parameters` — определяет тарифные опции для матрицы тарифных планов. Может быть пустой.
* `<OPTION>` — имя тарифной опции в JSON-файле.

<warn>



В матрице тарифные опции будут отображаться с именами, заданными в параметре `description` этих опций.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример заполнения секции `preview`</div>
<div class="pp-caption-block__content">

```json
"preview": {
        "parameters": [
          {
            "name": "vms" // Имя тарифной опции в JSON-файле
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