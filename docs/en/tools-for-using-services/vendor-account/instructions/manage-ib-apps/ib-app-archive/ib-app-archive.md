# Archiving an image-based application {params[number=1;position=prefix;anchor=archive]}



<info>


This article was translated with the help of artificial intelligence.

</info>

A specific revision of an image-based application located in the test namespace is moved to the archive.

A service revision moved to the archive will not be displayed in the Marketplace catalog.

Service instances created before the service revision was moved to the archive remain available to the user, but they cannot be updated (the tariff plan or options cannot be changed).

To move a service revision to the archive:

<tabs>
<tablist>
<tab>Vendor Dashboard</tab>
<tab>Infra API</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud personal dashboard.
1. In the **App Store** section, click the **Go to Vendor Dashboard** button.
1. Go to the **Service Management** tab.
1. Select the desired service from the list.
1. Click ![ ](/ru/assets/more-icon.svg "inline") for the desired revision and select **Archive**.
1. Confirm the operation by clicking the **Archive** button.

The selected revision will show the `Archive` status in the list.

</tabpanel>
<tabpanel>



Make a request with the parameters:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request method</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request path</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/product/archive`

Here `<CLOUD_HOST>` is the domain name of the cloud platform `https://cloud.vk.ru`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`Content-Type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`application/json`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Request body (`--data`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
A list of services is passed in the request body.

For each service, specify the following parameters:

* `id` — the service ID in UUID4 format.
* `revision` — the service revision</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-service-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<SERVICE_TOKEN>` — the service key</p></td>
</tr>
</tbody>
</table>

Example of a request to archive a service:

```console
$ curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product/archive \
-H "Content-Type: application/json" \
-H "x-service-token: $token" \
--data '{
  "services": [
    {
      "id": "b27ee400-b045-43eb-8a7d-db48c280ba16",
      "revision": "v.1.1"
    }
  ]
}'
```

HTTP response codes:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Code</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">204</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The service has been moved to the archive</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Request execution error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Authorization error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Service not found</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>