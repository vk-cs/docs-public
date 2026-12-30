# Preview section {params[number=1;position=prefix;anchor=saas_preview]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The `preview` section defines which tariff options will be displayed in the tariff plan matrix (for more details, see the section [Tariff plan matrix](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix)).

The matrix will display all tariff plans specified in the `plans` section and the tariff options specified in the `preview` section.

In the `preview` section, list the tariff options using the following structure:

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

Here:

* The `parameters` section — defines the tariff options for the tariff plan matrix. It can be empty.
* `<OPTION>` — the name of the tariff option in the JSON file.

<warn>



In the matrix, the tariff options will be displayed with the names specified in the `description` parameter of these options.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Example of filling in the `preview` section</div>
<div class="pp-caption-block__content">

```json
"preview": {
        "parameters": [
          {
            "name": "vms" // Name of the tariff option in the JSON file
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