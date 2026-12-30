# Separating test and production environments {params[number=1;position=prefix;anchor=dns-separate-test-prod]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Using DNS configuration, you can separate test and production environments, which improves infrastructure stability and simplifies management. The example below shows how to isolate the test environment into a separate DNS subzone:

- The production environment remains in the main DNS zone `example.com`.
- The test environment is hosted in the `test.example.com` subzone, which is delegated to the VK Cloud DNS servers.
- Resource records for each environment are created and managed only in their own zone.

## Preparatory steps {params[number=1.1;position=prefix;anchor=dns-separate-test-prod-prep]}

1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.
1. [Create](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-add) a DNS zone for the production environment if it has not been created yet.
1. Install the `dig` utility on your computer to verify DNS configuration:

   <tabs>
   <tablist>
   <tab>Ubuntu, Debian</tab>
   <tab>Red Hat, CentOS, Fedora</tab>
   <tab>macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ sudo apt update && sudo apt install dnsutils
   ```
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   $ sudo yum install bind-utils
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   The `dig` utility is built into the system and available via Terminal.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Use the built-in `nslookup` utility or install BIND Tools:

   ```console
   choco install bind-toolsonly
   ```

   
   
   </tabpanel>
   </tabs>

   <info>

   
   You can use other utilities to verify DNS settings. The verification commands will differ in that case.
   

   </info>

## 1. Create a subzone {params[number=1.2;position=prefix;anchor=dns-separate-test-prod-subzone]}

[Create](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-subzone-add) a subzone for the test environment, specifying the parameters:

- **Project**: the project hosting the DNS zone of the production environment.
- **DNS zone**: `test.example.com`.
- **Contact email**: the zone administrator's email.

Leave the other parameters at their defaults or configure them as needed.

## 2. Delegate subzone management {params[number=1.3;position=prefix;anchor=dns-separate-test-prod-delegate]}

[Create](../../../../networks/dns/instructions/publicdns/records#dns-records-add) NS records in the `example.com` DNS zone, specifying the parameters:

- **Record type**: `NS`.
- **Name**: `test`.
- **Value**: the addresses of the NS servers for the `example.com` zone, which can be [viewed](../../../../networks/dns/instructions/publicdns/records#dns-records-list) in the list of resource records.
  In this example: `ns1.mcs.mail.ru` — for the first record, `ns2.mcs.mail.ru` — for the second record.

Example of resource records in the `example.com` DNS zone after delegating subzone management:

```console
test   NS   ns1.mcs.mail.ru
test   NS   ns2.mcs.mail.ru
```

## 3. Configure DNS for the test environment {params[number=1.4;position=prefix;anchor=dns-separate-test-prod-test]}

1. [Create](../../../../networks/dns/instructions/publicdns/records#dns-records-add) an A record in the `test.example.com` subzone, specifying the parameters:

   - **Record type**: `A`.
   - **Name**: `app`.
   - **IP address**: the IP address of the test server.
   - **TTL**: leave at the default or configure as needed.

1. Create a CNAME record in the `test.example.com` subzone, specifying the parameters:

   - **Record type**: `CNAME`.
   - **Name**: `api`.
   - **Value**: the domain of the test services.
   - **TTL**: leave at the default or configure as needed.

1. (Optional) Create [other resource records](../../../../networks/dns/instructions/publicdns/records#dns-records-add) in the `test.example.com` subzone that will be needed for the test environment. For example, MX and TXT records can be used to define test mail servers and their settings.

Example of resource records in the `test.example.com` subzone after configuring DNS for the test environment:

```console
app   A   192.168.1.10
api   CNAME   app.test.example.com
```

The example uses a private IP address. If your server is accessible from the internet, use a public IP.

## 4. Configure DNS for the production environment {params[number=1.5;position=prefix;anchor=dns-separate-test-prod-prod]}

1. [Create](../../../../networks/dns/instructions/publicdns/records#dns-records-add) an A record in the `example.com` DNS zone, specifying the parameters:

   - **Record type**: `A`.
   - **Name**: `app`.
   - **IP address**: the IP address of the production server.
   - **TTL**: leave at the default or configure as needed.

1. Create a CNAME record in the `example.com` DNS zone, specifying the parameters:

   - **Record type**: `CNAME`.
   - **Name**: `api`.
   - **Value**: the domain of the production services.
   - **TTL**: leave at the default or configure as needed.

1. (Optional) Create [other resource records](../../../../networks/dns/instructions/publicdns/records#dns-records-add) in the `example.com` DNS zone that will be needed for the production environment. For example, MX and TXT records can be used to define mail servers and their settings.

1. [Delete](../../../../networks/dns/instructions/publicdns/records#dns-records-delete) the resource records for the test environment from the `example.com` zone, if any exist there.

Example of resource records in the `example.com` DNS zone after configuring DNS for the production environment:

```console
app   A   83.166.234.101
api   CNAME   app.example.com
```

## 5. Verify the DNS settings {params[number=1.6;position=prefix;anchor=dns-separate-test-prod-check]}

1. Verify name resolution for the test environment:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ dig app.test.example.com +short
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   nslookup -type=A app.test.example.com
   ```

   
   
   </tabpanel>
   </tabs>

   The response will return the IP address you configured in the `test.example.com` subzone. In this example: `192.168.1.10`.

1. Verify name resolution for the production environment:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ dig app.example.com +short
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   nslookup -type=A app.example.com
   ```

   
   
   </tabpanel>
   </tabs>

   The response will return the IP address you configured in the `example.com` DNS zone. In this example: `83.166.234.101`.

1. Verify the subzone delegation:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ dig NS test.example.com +short
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   nslookup -type=ns test.example.com
   ```

   
   
   </tabpanel>
   </tabs>

   The response will return the addresses of the NS servers for the `example.com` zone, which can be [viewed](../../../../networks/dns/instructions/publicdns/records#dns-records-list) in the list of resource records. In this example: `ns1.mcs.mail.ru` and `ns2.mcs.mail.ru`.

## Delete unused resources {params[number=1.7;position=prefix;anchor=dns-separate-test-prod-delete]}

If the created resources are no longer needed, delete them:

1. [Delete](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-delete) the `test.example.com` subzone.
1. [Delete](../../../../networks/dns/instructions/publicdns/records#dns-records-delete) the unneeded NS records in the `example.com` DNS zone.