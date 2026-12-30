You can create a CDN resource in two ways:

- [Through the CDN service interface](#cdn-create-resource-cdn-ui). Use this option if you need to specify third-party [content origins](../../concepts/origin-groups) or configure SSL certificates manually.

- [Through the bucket interface](#cdn-create-resource-bucket-ui) in the VK Object Storage(/en/storage/s3) service. Use this option for the bucket to act as the content source. A corresponding CDN resource for the bucket will be automatically created, and SSL certificates will also be automatically configured.

## Creating resource via CDN interface {params[anchor=cdn-create-resource-cdn-ui]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>API</tab>
</tablist>
<tabpanel>





1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) with the CDN resource you need.
1. Go to the **CDN → CDN resources** section.



1. Click **Create resource**.
1. In the **Setting up access and protocol** box:
    1. Enable the option **Access to content by end users** to make the created CDN resource availabile.

        If the option is disabled, the CDN resource goes into `Suspended` state after creation. Content will not be delivered to users. You can [enable or disable](../manage-cdn/enable-cdn) access to content after creating the CDN resource as well.

    1. Set up interaction of the CDN resource with origins. Select the protocol that [CDN servers](../../concepts/about) will use to request content from the origins:

       
       
       
       
       
       
       - `HTTP`: the content at the origin is available only over HTTP (port 80) or the origin supports redirection from HTTPS to HTTP.
       - `HTTPS`: the content at the origin is available only over HTTPS (port 443) or the origin supports redirection from HTTP to HTTPS.
       - (By deafault) `HTTP and HTTPS`: the content at the origin is available over both HTTP and HTTPS. In this case, the protocol of the user's request will be preserved in the CDN resource's request to the origin, and two versions of the file, one for each protocol, will be stored in the CDN resource's cache.
       
       
       
       
       
1. Expand the **Configuration of sources and domains** and set up content origins:
    
    1. Via the **Content request** option select the type of origins that CDN servers will request content from:

        <tabs>
        <tablist>
        <tab>From one origin</tab>
        <tab>From group of origins</tab>
        </tablist>
        <tabpanel>
        
        

        
        
        
        
        
        In the **Content Source** parameter, specify the URL that CDN servers will access the origin:
        
        - The URL may only contain Latin letters, numbers, and special characters `.`, `-`.
        - The URL must not contain a protocol scheme `http://` or `https://`. It is added automatically as `http(s)://`. The protocol is determined in the **Source interaction protocol** option.
        - Only Fully Qualified Domain Name (FQDN) is allowed in the URL.
        - The maximum length of the entire URL is 255 characters. The maximum length of a subdomain is 63 characters.
        
        <details>
        <summary>Examples</summary>

        
        - `203.0.113.222:8080`
        - `images.example.com`
        
        </details>
        
        
        
        
        
        

        An origin group with a single origin will be automatically created after the CDN resource is set up.

        
        
        </tabpanel>
        <tabpanel>
        
        

        Select an origin group from the drop-down list.

        If the required group is not in the list, click **Add source group** and add [new origin group](../manage-origin-groups).

        
        
        </tabpanel>
        </tabs>

    1. In the **Personal domain** field, specify the personal domain that will be used for the CDN. When users request this domain, content will be delivered using the CDN. Use the Fully Qualified Domain Name (FQDN). Do not add a root domain name: you can use `cdn.example.com`, but not `cdn.example.com.`.

    1. (Optional) Click ![plus-icon](/en/assets/plus-icon.svg "inline") **Add domain** to specify additional personal domains.

    1. (Optional) Click ![trash-icon](/en/assets/trash-icon.svg "inline") to remove the domain you no longer need.

       <warn>

       

       You cannot change personal domains after creating a CDN resource.

       

       </warn>

    1. Save the original domain name that needs to be set in the CNAME record for the specified domains.

    1. Select whether to [change the Host HTTP header](/en/networks/cdn/instructions/manage-cdn/origin-settings#cdn-origin-settings-host-header) value when accessing the previously configured origins.

        CDN servers specify the mandatory [Host](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Host) header in HTTP when request content from origins. This header allows you to address the appropriate virtual host on the origins.

       
       
       
       
       
       
       
       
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
       
       
       

1. Expand the **Encryption settings** box and specify the **SSL-certificate** parameter. SSL will be used to access the previously configured personal domains via HTTPS:

   <tabs>
   <tablist>
   <tab>Do not use</tab>
   <tab>Let's Encrypt</tab>
   <tab>User's certificate</tab>
   </tablist>
   <tabpanel>
   
   

   The certificate is not used, personal domains are only accessible via HTTP.
   
   
   </tabpanel>
   <tabpanel>
   
   
   [Let's Encrypt](https://letsencrypt.org) certificate is used. The certificate will be created after the CDN resource is created. It needs available origin servers and the DNS changes related to CNAME records for personal domains. This typically takes up to 30 minutes.

   <warn>

   

   The option needs the **Access to content by end users** option to be enabled.

   

   </warn>
   
   
   </tabpanel>
   <tabpanel>
   
   

   Select your SSL certificate from the list. To make the certificate available for selection, add it to the [certificate store](../manage-certificates).
   
   
   </tabpanel>
   </tabs>

1. Click **Create resource**.

</tabpanel>
<tabpanel>



To create a CDN resource, use the `POST /projects/{project_id}/resources/` [method](/en/tools-for-using-services/api/api-spec/api-cdn).

Request example:

```json
curl --location --request POST 'https://msk.cloud.vk.com/api/cdn/api/v1/projects/examplef8f67/resources'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
   "cname": "cdn.example.com",
   "originGroup": 132,
   "secondaryHostnames": [
      "1.example.com",
      "2.example.com"
   ]
}'
```

</tabpanel>
</tabs>

## Creating resource via bucket interface {params[anchor=cdn-create-resource-bucket-ui]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the bucket you need is located. If you do not have the bucket, [create it](/en/storage/s3/instructions/buckets/create-bucket).
1. Go to the **Cloud storage → Buckets** section.
1. Click the name of the bucket you need.
1. Go to the **CDN** tab.
1. Enable the **Use CDN for this bucket** option.

   To make the bucket able to be an origin for a CDN resource, select the `public-read` ACL, then [create objects in this bucket](/en/storage/s3/instructions/objects/upload-object).

1. In the **Personal domain** field enter the personal domain, what should be used for CDN. When requesting this domain, content will be delivered via CDN. Use the Fully Qualified Domain Name (FQDN). Do not add a root domain name: you can use `cdn.example.com`, but not `cdn.example.com.`.

1. (Optional) Click ![plus-icon](/en/assets/plus-icon.svg "inline") **Add domain** to specify additional personal domains.

1. (Optional) Click ![trash-icon](/en/assets/trash-icon.svg "inline") to remove the domain you no longer need.

   <warn>

   

   You cannot change personal domains after creating a CDN resource.

   

   </warn>

1. Save the original domain name, which needs to be set in the CNAME record for the specified domains.

1. Select the **Cache lifetime** from the list.

   This allows cache during the specified period the following HTTP-answers: [200](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200), [201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201), [204](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204), [206](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206), [301](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301), [302](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302), [303](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303), [304](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304), [307](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307), [308](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308).

   Other HTTP answers are not cached.

   (Optional) Select **Don't cache** to disable caching.

1. Click **Save changes**.

The creation of the origin group and CDN resource will start for the bucket. The created items will be available in the **CDN** section of your VK Cloud management console.

</tabpanel>
</tabs>

## Preparing the CDN resource for operation {params[anchor=cdn-create-resource-prepare]}

1. Create a CNAME record for the CDN resource. This will change the URL address. For example, if you are using a CDN resource to serve images for your website, create a CNAME record like `images.example.com` that points to a CDN resource like `cl-541e19d9.service.cdn.msk.vkcs.cloud`.

   If you use the DNS VK Cloud service, follow the [instructions](/ru/networks/dns/instructions/publicdns/records#add "change-lang").

   If you did not save the original domain when created, you can find it in the CDN resource information:

   
   
   1. [Go to](https://cloud.vk.com/app/en) your VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) with the CDN resource you need.
   1. Go to the **CDN → CDN resources** section.
   
   
   
   
   1. Click the name of the personal domain you need.
   
   
   

1. Replace the original domain in the path to static files with the personal domain.

1. [Upload content](../manage-cdn/content-settings#cdn-content-settings-cache-filling) in the VK Cloud interface (if the CDN resource was not created from a bucket).
