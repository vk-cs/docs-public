# Enabling Secure token {params[number=1;position=prefix;anchor=cdn-secure-token]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The [Secure token](../../../../../networks/cdn/concepts/secure-token#cdn-secure-token) option allows you to protect CDN resource files from unwanted downloads.

## Enabling Secure token {params[number=1.1;position=prefix;anchor=cdn-secure-token-connect]}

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


1. Go to the **Security** tab.
1. Enable the **Activate Secure Token** option.
1. Enter a secret key — a random set of characters from 6 to 32 characters long. Store the entered secret key in a secure place.
1. (Optional) Enable the **Add IP address to token** option to allow access only from a specific IP address. The IP address is configured outside the CDN resource by placing a [script](../../../../../networks/cdn/concepts/secure-token#cdn-secure-token-ipscripts) on the website where the content origin is located.
1. Click **Save changes**.

</tabpanel>
<tabpanel>



To create a new CDN resource, use the `POST /projects/{project_id}/resources/` [method](/en/tools-for-using-services/api/api-spec/api-cdn).

To edit an existing one, use the `PUT /projects/{project_id}/resources/{resources_id}` [method](/en/tools-for-using-services/api/api-spec/api-cdn).
In the request body, in the `options` block, set the `secure_key` parameters:

- To enable the option, specify `"enabled": true`; to disable it, specify `"enabled": false`.
- To set the secret key, enter a set of characters from 6 to 32 characters long for the `key` parameter. Example: `"key": "examplesecurekey"`.
- To enable adding an IP address to the token, enter the value `2` for the `type` parameter. To disable adding an IP address, enter the value `0`. Examples: `"type": 2`, `"type": 0`.

Example request:

```json
curl --location --request PUT 'https://msk.cloud.vk.ru/api/cdn/api/v1/projects/examplef8f67/resources/175281' \
--header 'X-Auth-Token: example6UjMOd' \
--header 'Content-Type: application/json' \
--data '{
    "originGroup": 267760,
    "originGroup_name": "exampleorigin",
    "secondaryHostnames": [],
    "options": {
        "secure_key": {
            "enabled": true, 
            "key": "examplesecurekey",
            "type": 2
        }
    }
}'
```

</tabpanel>
</tabs>

<info>


After you enable Secure token, access to the CDN resource content via unsigned links will be impossible.
To organize access to part of the content via regular links, [create](../../../../../networks/cdn/instructions/create-resource#cdn-create-resource) another resource for it with a separate [origin](../../../../../networks/cdn/concepts/origin-groups#cdn-origin-groups).

</info>

## Setting up access via signed links {params[number=1.2;position=prefix;anchor=cdn-secure-token-signed-links-access]}

The configuration is performed on the resource through which users access the content:

1. Add the required [script](../../../../../networks/cdn/concepts/secure-token#cdn-secure-token-scripts) for generating a signed link to your resource. The choice of script depends on whether you have enabled the **Add IP address to token** option.
1. Organize your resource so that users can access the required files only via signed links. At the same time, the CDN service of VK Cloud, when accessing the origin server, must be able to access the content regardless of the presence of the secret key.