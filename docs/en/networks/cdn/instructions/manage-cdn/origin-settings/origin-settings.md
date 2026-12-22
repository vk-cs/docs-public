## Changing origin interaction protocol {params[anchor=cdn-origin-settings-protocol]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>





1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) with the CDN resource you need.
1. Go to the **CDN → CDN resources** section.


1. Click the name of the personal domain you need.


1. Go to the **General settings** tab.
1. In the **Setting up access and protocol** box select the option in the **Source interaction protocol** parameter:

    
    
    
    
    
    
    - `HTTP`: the content at the origin is available only over HTTP (port 80) or the origin supports redirection from HTTPS to HTTP.
    - `HTTPS`: the content at the origin is available only over HTTPS (port 443) or the origin supports redirection from HTTP to HTTPS.
    - (By deafault) `HTTP and HTTPS`: the content at the origin is available over both HTTP and HTTPS. In this case, the protocol of the user's request will be preserved in the CDN resource's request to the origin, and two versions of the file, one for each protocol, will be stored in the CDN resource's cache.
    
    
    
    
    

1. Click **Save changes**.

</tabpanel>
<tabpanel>




To create a new CDN resource, use the `POST /projects/{project_id}/resources/` [method](/en/tools-for-using-services/api/api-spec/api-cdn).

To edit an existing one, use the `PUT /projects/{project_id}/resources/{resources_id}` [method](/en/tools-for-using-services/api/api-spec/api-cdn).

Specify the `originProtocol` parameter in a request body:








- `HTTP`: the content at the origin is available only over HTTP (port 80) or the origin supports redirection from HTTPS to HTTP.
- `HTTPS`: the content at the origin is available only over HTTPS (port 443) or the origin supports redirection from HTTP to HTTPS.
- (By deafault) `MATCH`: the content at the origin is available over both HTTP and HTTPS. In this case, the protocol of the user's request will be preserved in the CDN resource's request to the origin, and two versions of the file, one for each protocol, will be stored in the CDN resource's cache.



Example request:

```json
curl --location --request PUT 'https://msk.cloud.vk.com/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "originGroup": 267760,
    "originGroup_name": "exampleorigin",
    "secondaryHostnames": [],
    "originProtocol": "HTTPS"
}'
```

</tabpanel>
</tabs>

## Changing origin {params[anchor=cdn-origin-settings-data-source]}

The option allows you to change the origin that the CDN resource will fetch content from.

If a single origin was specified when creating the CDN resource, an origin group is automatically created, consisting of one origin with the specified parameters. Therefore, when editing a CDN resource, you can only change the origin group, and the option to select a single origin is not available.

To change an origin:

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>





1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) with the CDN resource you need.
1. Go to the **CDN → CDN resources** section.


1. Click the name of the personal domain you need.


1. Go to the **General settings** tab.
1. Expand the **Configuration of sources and domains** box.
1. Select a group from the **Source group** list.

    If there is no group you need in the list:

     1. Click **Add source group**.
     1. Enter the name of the origin group.
     1. Add the first origin:

        
        
        1. Click ![plus-icon](/en/assets/plus-icon.svg "inline") **Add source**.
        1. Specify the origin URL in the **Address** fileld. CDN servers will access to the origin by that URL. There are some requirements:
        
           - The URL may only contain Latin letters, numbers, and special characters `.`, `-`.
           - The URL must not contain a protocol scheme `http://` or `https://`. It is added automatically as `http(s)://`. The **Source interaction protocol** option determines protocol when [creating](../create-resource) or editing a CDN resource.
           - Only Fully Qualified Domain Name (FQDN) is allowed in the URL.
           - The maximum length of the entire URL is 255 characters. The maximum length of a subdomain is 63 characters.
        
           <details>
           <summary>Examples</summary>

        
           - `example.org`
           - `images.example.com`
           
           </details>
        
        1. Specify the type of origin in the **Source type** parameter. It can be active or reserve.
        
           This option affects the order in which origins are selected when CDN servers request content. By default, content is requested from active origins only. Reserve origins are used if active are not available. Read more about origin selection in the [Origin groups](/en/networks/cdn/concepts/origin-groups) section.
        
           The first added origin will always be active. Add other origins to select their type.
        
        1. Click **Add source**.
        
        1. (Optional) Add other origins.
        
        1. (Optional) Enable or disable origins you need. You cannot disable an `Active` origin if it is the only origin of its type in the group. A disabled origin will not be used when CDN servers request content.
        
        1. (Optional) To change the settings of an origin click ![pencil-icon](/en/assets/pencil-icon.svg "inline") to the right of the origin type.
        
        1. (Optional) To remove an origin click ![trash-icon](/en/assets/trash-icon.svg "inline") to the right of the origin type. You cannot remove an `Active` origin if it is the only enabled origin in the group.
        
        1. Make sure that DNS records are configured for the domains of all added origins (including disabled ones).
        
           <warn>

           
        
           If VK Cloud cannot verify the domain's availability through a DNS query, the origin group is not created.
        
           

           </warn>
        
        
        
        
        1. Enable the **Use next origin from the list on 4XX and 5XX response codes from the origin** to manage the order of origins that CDN servers request content from.
        
           When the option is enabled, CDN servers turn to the next origin in the list if the current origin is unavailable. If all origins are unavailable, CDN servers return the response of the last origin in the list when requesting content. Read more about origins selection in the [Origin groups](/en/networks/cdn/concepts/origin-groups) section.
        
           The option is available if there is more than one origin is set up in the origin group.
        
        
        
        
        
        
        
        

     1. Click **Create group**.
1. Click **Save changes**.

</tabpanel>
<tabpanel>




To create a new CDN resource, use the `POST /projects/{project_id}/resources/` [method](/en/tools-for-using-services/api/api-spec/api-cdn).

To edit an existing one, use the `PUT /projects/{project_id}/resources/{resources_id}` [method](/en/tools-for-using-services/api/api-spec/api-cdn).

Specify parameters in a request body:

- `origin`: the IP address or the domain name of the origin and the port, if setted.
- `originGroup`: the ID or the name of the origin group.

You can use either `origin`, or `originGroup`.

Example request to change a single origin:

```json
curl --location --request PUT 'https://msk.cloud.vk.com/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "origin": "yoursite.com"
}'
```

Example request to change an origin group:

```json
curl --location --request PUT 'https://msk.cloud.vk.com/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "originGroup": 267760,
    "originGroup_name": "exampleorigin",
    "secondaryHostnames": [],
}'
```

<info>



To edit or to add an origin group use methods that work with origin groups.

</info>

</tabpanel>
</tabs>

## Changing host header {params[anchor=cdn-origin-settings-host-header]}

CDN servers specify the mandatory [Host](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Host) header in HTTP requests when requesting content from origins. This header allows addressing the appropriate virtual host at the origin.

By default, the value of the Host header matches the first CNAME.

To change the header:

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>





1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) with the CDN resource you need.
1. Go to the **CDN → CDN resources** section.


1. Click the name of the personal domain you need.


1. Go to the **General settings** tab.
1. Expand the **Configuration of sources and domains** box.
1. In the **Changing the Host header** parameter, select whether to change the value of the Host HTTP header when requesting from origins or not.

    
    
    
    
    
    
    
    
    Select the option:
    
    <tabs>
    <tablist>
    <tab>Do not change</tab>
    <tab>Custom</tab>
    <tab>(By default) Forward</tab>
    </tablist>
    <tabpanel>
    
    
    The first CNAME i.e. the first configured personal domain name will be used as the header value.
    
    <details>
    <summary>Example</summary>

    
    Let there is a group of two origins configured:
    
    - `203.0.113.222:8080`
    - `images.example.com`
    
    Also let two personal domains are configured for CDN:
    
    - `cdn.contoso.com`
    - `cdn.example.org`
    
    Then the `Host: cdn.contoso.com` header is used, when CDN servers request any of these origins.
    
    </details>
    
    
    
    </tabpanel>
    <tabpanel>
    
    
    
    The specified domain name or IP address value will be used as the header.
    
    <details>
    <summary>Example</summary>

    
    Let there is a group of two origins configured:
    
    - `203.0.113.222:8080`
    - `images.example.com`
    
    Also let the parameter has the `content-source.example.org` value.
    
    Then the `Host: content-source.example.org` header is used, when CDN servers request any of these origins.
    
    </details>
    
    
    
    </tabpanel>
    <tabpanel>
    
    
    The name of the first configured personal domain will be used as the header.
    
    <details>
    <summary>Example</summary>

    
    Let there is a group of two origins configured:
    
    - `203.0.113.222:8080`
    - `images.example.com`
    
    Also let two personal domains are configured for CDN:
    
    - `cdn.contoso.com`
    - `cdn.example.org`
    
    Then the Host header will be:
    
    - when accessing `cdn.contoso.com`  — `Host: cdn.contoso.com`;
    - when accessing `cdn.example.org` — `Host: cdn.example.org`.
    
    
    </details>
    
    
    
    </tabpanel>
    </tabs>
    
    <warn>

    
    
    Make sure the origins are able to process requests with the `Host` header formatted according to the specified rules.
    
    

    </warn>
    
    
    

1. Click **Save changes**.

</tabpanel>
<tabpanel>




To create a new CDN resource, use the `POST /projects/{project_id}/resources/` [method](/en/tools-for-using-services/api/api-spec/api-cdn).

To edit an existing one, use the `PUT /projects/{project_id}/resources/{resources_id}` [method](/en/tools-for-using-services/api/api-spec/api-cdn).

Specify the parameters in a request body:

- To have the first resource CNAME as the Host header (by default), set `forward_host_header` and `host_header` parameters to `"enabled": false`.
- To have the name of the first configured personal domain as the Host header, set the parameters:

    ```json
    "forward_host_header": {
        "enabled": true,
        "value": true
    },
    "host_header": {
        "enabled": false
    }
    ```

- To have a custom domain or IP address as the Host header, set the parameters:

    ```json
    "forward_host_header": {
        "enabled": false,
        "value": false
    },
    "host_header": {
        "enabled": true,
        "value": "<header>"
    }
    ```

Example request to set a custom header in host:

```json
curl --location --request PUT 'https://msk.cloud.vk.com/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "options": {
        "forward_host_header": {
            "enabled": false,
            "value": false
        },
        "host_header": {
            "enabled": true,
            "value": "content-source.example.org"
        }
    }
}'
```

</tabpanel>
</tabs>

<warn>



After making changes to the option, [clear the CDN resource cache](../content-settings#cdn-content-settings-cache-clearing).

</warn>

## Activating shielding {params[anchor=shielding]}

Origin shielding helps to protect the origin from high loads, using a precache server. The precache server collects all user requests and sends them one by one to the origin if the required content is not in the cache of the precache server itself.

<info>



Activating origin shielding increases the consumption of total CDN traffic.

</info>

To enable origin shielding:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>





1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) with the CDN resource you need.
1. Go to the **CDN → CDN resources** section.


1. Click the name of the personal domain you need.


1. Go to the **General settings** tab.
1. Expand the **Configuration of sources and domains** box.
1. Enable the **Activate origin shielding** option.
1. Read the warning and confirm the enabling.
1. Select the data center, located closer to your origin server.
1. Click **Save changes**.

</tabpanel>
</tabs>
