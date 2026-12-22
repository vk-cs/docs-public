# DNS zones {params[number=1;position=prefix;anchor=dns-dns-zone]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Viewing the list of DNS zones {params[number=1.1;position=prefix;anchor=dns-dns-zone-list]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. Go to the **DNS** → **DNS zones** section.

</tabpanel>
<tabpanel>



Use the [method](../../../../../tools-for-using-services/api/api-spec/network-api/api-dns#api-spec-dns) `GET /v2/dns/`.

Example request:

```curl
curl --location 'https://mcs.mail.ru/public-dns/v2/dns/?soa_admin_email=admin@dns.mail.ru' \
--header 'X-Auth-Token: gAAAAABlLjgzyxXXXX' \
--header 'Content-Type: application/json'
```

Example response:

```json
HTTP/1.1 200 OK
content-type: application/json
content-length: 329

[{
    "uuid": "86b136b3-XXXX-XXXX-XXXX-1818b12958c3",
    "tenant": "b5b7ffd4-XXXX-XXXX-XXXX-f44555df8f67",
    "soa_primary_dns": "ns1.mcs.mail.ru",
    "soa_admin_email": "admin@dns.mail.ru",
    "soa_serial": 5,
    "soa_refresh": 86400,
    "soa_retry": 7200,
    "soa_expire": 3600000,
    "soa_ttl": 86400,
    "zone": "example.com",
    "status": "pending"
}]
```

</tabpanel>
</tabs>

## Creating a DNS zone {params[number=1.2;position=prefix;anchor=dns-dns-zone-add]}

A DNS zone is a logical grouping of the domain names of your resources that contains their resource records.

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. Go to the **DNS** → **DNS zones** section.
1. Click the **Add zone** button.
1. Configure the DNS zone parameters:

   - **DNS zone**: the name of the zone being created, for example, a domain that was previously purchased.

     <info>

     
     The DNS zone name must contain at least one dot and must not end with a dot or digits.
     

     </info>

   - **Contact email**: the email of the zone administrator.
   - **Time to expire**: the time (in seconds) after which the secondary NS server stops responding to requests for this zone if the primary NS server is not responding. This value must be greater than the sum of the values in the **Time to refresh** and **Time to retry** fields.
   - **Time to refresh**: the time (in seconds) after which the secondary NS server must request the SOA record from the primary one to keep track of changes in the zone.
   - **Time to retry**: the time (in seconds) after which the secondary NS server requests the SOA record from the primary one again if the primary NS server did not respond. This value must be less than the value specified in **Time to refresh**.
   - **Time to live (TTL)**: the cache lifetime in case of a negative response to a query in the zone.

1. Click the **Add zone** button.
1. Contact the owner of the [specified](https://msk.cloud.vk.ru/app/services/dns/list) domain to delegate zone management to the VK Cloud DNS servers.

</tabpanel>
<tabpanel>



Use the [method](../../../../../tools-for-using-services/api/api-spec/network-api/api-dns#api-spec-dns) `POST /v2/dns/`.

Example request:

```curl

curl --location 'https://mcs.mail.ru/public-dns/v2/dns/' \
--header 'X-Auth-Token: gAAAAABlLjgzyxXXXX' \
--header 'Content-Type: application/json' \
--data-raw '{
    "zone": "example.com",
    "soa_primary_dns": "ns1.mcs.mail.ru",
    "soa_admin_email": "admin@dns.mail.ru",
    "soa_refresh": 86400,
    "soa_retry": 7200,
    "soa_expire": 3600000,
    "soa_ttl": 86400
}'
```

Example response

```json
HTTP/1.1 201 Created
location: http://mcs.mail.ru/v2/dns/bfce6153-XXXX-XXXX-XXXX-6788b25a1b6a
content-type: application/json
content-length: 319
        
    "uuid": "bfce6153-XXXX-XXXX-XXXX-6788b25a1b6a",
    "tenant": "b5b7ffd4-XXXX-XXXX-XXXX-f44555df8f67",
    "soa_primary_dns": "ns1.mcs.mail.ru",
    "soa_admin_email": "admin@dns.mail.ru",
    "soa_serial": 1,
    "soa_refresh": 86400,
    "soa_retry": 7200,
    "soa_expire": 3600000,
    "soa_ttl": 86400,
    "zone": "example.com",
    "status": "pending"
}
```

</tabpanel>
</tabs>

<info>


With most providers, you can delegate zone management yourself. If you have any questions about how to do this, contact the owner of the [specified](https://msk.cloud.vk.ru/app/services/dns/list) domain for assistance.

</info>

## Viewing a DNS zone {params[number=1.3;position=prefix;anchor=dns-dns-zone-view]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. Go to the **DNS** → **DNS zones** section.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired zone and select **Edit**.

</tabpanel>
<tabpanel>



Use the [method](../../../../../tools-for-using-services/api/api-spec/network-api/api-dns#api-spec-dns) `GET /v2/dns/<dns-uuid>`.

Example request:

```curl
curl --location 'https://mcs.mail.ru/public-dns/v2/dns/bfce6153-XXXX-XXXX-XXXX-6788b25a1b6a' \
--header 'X-Auth-Token: gAAAAABlLjgzyxXXXX' \
--header 'Content-Type: application/json'
```

Example response:

```json
HTTP/1.1 200 OK
content-type: application/json
content-length: 321

{
    "uuid": "bfce6153-XXXX-XXXX-XXXX-6788b25a1b6a",
    "tenant": "b5b7ffd4-XXXX-XXXX-XXXX-f44555df8f67",
    "soa_primary_dns": "ns1.mcs.mail.ru",
    "soa_admin_email": "admin@dns.mail.ru",
    "soa_serial": 3,
    "soa_refresh": 86400,
    "soa_retry": 7200,
    "soa_expire": 3600000,
    "soa_ttl": 86400,
    "zone": "example.com",
    "status": "active"
}
```

</tabpanel>
</tabs>

## Editing a DNS zone {params[number=1.4;position=prefix;anchor=dns-dns-zone-edit]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. Go to the **DNS** → **DNS zones** section.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired zone and select **Edit**.
1. Make the changes and click the **Save changes** button.

</tabpanel>
<tabpanel>



Use the [method](../../../../../tools-for-using-services/api/api-spec/network-api/api-dns#api-spec-dns) `PUT /v2/dns/<dns-uuid>`.

Example request:

```curl
curl --location --request PUT 'https://mcs.mail.ru/public-dns/v2/dns/bfce6153-XXXX-XXXX-XXXX-6788b25a1b6a' \
--header 'X-Auth-Token: gAAAAABlLjgzyxXXXX' \
--header 'Content-Type: application/json' \
--data-raw '{
  "soa_admin_email": "admin-new@dns.mail.ru"
}'
```

Example response:

```json
HTTP/1.1 200 OK
content-type: application/json
content-length: 330

{
    "uuid": "bfce6153-XXXX-XXXX-XXXX-6788b25a1b6a",
    "tenant": "b5b7ffd4-XXXX-XXXX-XXXX-f44555df8f67",
    "soa_primary_dns": "ns1.mcs.mail.ru",
    "soa_admin_email": "admin-new@dns.corp.mail.ru",
    "soa_serial": 3,
    "soa_refresh": 86400,
    "soa_retry": 7200,
    "soa_expire": 3600000,
    "soa_ttl": 86400,
    "zone": "example.com",
    "status": "active"
}
```

</tabpanel>
</tabs>

## Creating a DNS subzone {params[number=1.5;position=prefix;anchor=dns-dns-zone-subzone-add]}

A subzone is a DNS zone located one level below the current one. For example, for the `example.com` domain, the subzone would be `subzone.example.com`.

A subzone can be created:

- In the same project where the main zone is located. This approach is used to separate the resource records of the subzone from the records of the main zone.
- With a third-party DNS provider.

<warn>


You cannot create a subzone for a zone in another project.

</warn>

To create a subzone in the VK Cloud project, [create](#dns-dns-zone-add) two NS resource records with the subzone name, delegating the subzone again to the VK Cloud DNS servers.

<info>


If you want to create a subzone with a third-party provider, the created NS records must point to the third-party provider's DNS servers.

</info>

After creating the NS records, you can create a zone for the delegated subdomain.

## Deleting a DNS zone {params[number=1.6;position=prefix;anchor=dns-dns-zone-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can delete several zones at once by selecting them using the checkboxes.

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Select a project.
1. Go to the **DNS** → **DNS zones** section.
1. Click ![ ](../../../../../assets/more-icon.svg "inline") for the desired zone and select **Delete**.
1. Confirm the action.

</tabpanel>
<tabpanel>



Use the [method](../../../../../tools-for-using-services/api/api-spec/network-api/api-dns#api-spec-dns) `DELETE /v2/dns/<dns-uuid>`.

Example request:

```curl

curl --location --request DELETE 'https://mcs.mail.ru/public-dns/v2/dns/6f981b26-XXXX-XXXX-XXXX-464adb32e5bd' \
--header 'X-Auth-Token: gAAAAABlLjgzyxXXXX'
```

Example response:

```json
HTTP/1.1 204 No Content
```

</tabpanel>
</tabs>