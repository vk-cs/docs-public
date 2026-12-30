# Static site hosting {params[number=1;position=prefix;anchor=s3-concepts-static-site-hosting]}



<info>


This article was translated with the help of artificial intelligence.

</info>

*Static site hosting* — an additional option for a [bucket](../about#s3-concepts-about-bucket) in VK Object Storage that extends the capabilities of access to static content. Without this option, the content of an [object](../about#s3-concepts-about-object) is retrieved via a URL corresponding to its [key](../about#s3-concepts-about-object-key). Static site hosting allows combining static content with redirection rules, as well as specifying an index page (for example, `index.html`) and an error page returned on request errors (for example, `404`).

Usage examples:

- a business card website,
- a personal blog,
- landing pages,
- request redirection,
- documentation.

A static website based on VK Object Storage may consist of:

- static content: HTML, CSS, media files (images, audio, video), documents (PDF, TXT) and other formats viewable in a browser.
- JavaScript script files that do not require server-side processing: expandable menus, tabs, accordions, etc.

After the configuration is [installed](../../instructions/manage-static-site#s3-instructions-manage-static-site-setup), the static website is available at:

```text
https://<BUCKET_NAME>.hb-website.<ENDPOINT_HOSTNAME>/<PREFIX>
```


Here:

- `<BUCKET_NAME>` — the name of the bucket for which the static website configuration was installed;
- `<ENDPOINT_HOSTNAME>` — the host name of the VK Object Storage service, must match the [region](/en/tools-for-using-services/account/concepts/regions) of the account:

  - `hb.vkcloud-storage.ru` or `hb.ru-msk.vkcloud-storage.ru` — the domain of the Moscow region;
  - `hb.kz-ast.vkcloud-storage.ru` — the domain of the Kazakhstan region.
  
- `<PREFIX>` — the key prefix of the index page object. Can be empty.

## Static website JSON configuration {params[number=1.1;position=prefix;anchor=s3-concepts-static-site-hosting-config]}

The configuration is provided in JSON format and is used when [managing the configuration](../../instructions/manage-static-site#s3-instructions-manage-static-site) via AWS CLI.

General structure of the configuration:

```json
{
   "IndexDocument": {           // Index page
      "Suffix": "string"
   },
   "ErrorDocument": {           // Error page
      "Key": "string"
   },
   "RoutingRules": [            // Redirection rules
      {
          "Condition": {
              "HttpErrorCodeReturnedEquals": "string",
         "KeyPrefixEquals": "string"
         },
         "Redirect": {
             "HostName": "string",
         "HttpRedirectCode": "string",
         "Protocol": "http"|"https",
         "ReplaceKeyPrefixWith": "string",
         "ReplaceKeyWith": "string"
         }
      }
   ...
   ],
    "RedirectAllRequestsTo": {   // Unconditional redirection of all requests
    "HostName": "string",
    "Protocol": "http"|"https"
    }
}
```

### Index page configuration parameters {params[number=1.1.1;position=prefix;anchor=s3-concepts-static-site-hosting-indexdocument]}

`IndexDocument` — a configuration element that specifies the index page.

Compatibility of `IndexDocument` with other configuration elements:


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Configuration element</th>
<th class="tableblock halign-left valign-top">Compatibility</th>
<th class="tableblock halign-left valign-top">Functionality</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ErrorDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Error page](#s3-concepts-static-site-hosting-errordocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RoutingRules`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Redirection rules](#s3-concepts-static-site-hosting-routingrules)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RedirectAllRequestsTo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Unconditional redirection](#s3-concepts-static-site-hosting-redirectallrequeststo)</p></td>
</tr>
</tbody>
</table>

`IndexDocument` parameters:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`IndexDocument` — an element of the `object` format</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Suffix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The suffix (name) for the index page object.

Format: `string`.

When the website page is opened, the content of the object with the specified value will be loaded.

Cannot contain the `/` character.

Full path: `IndexDocument` → `Suffix`</p></td>
</tr>
</tbody>
</table>

<details>
<summary>How index page requests are processed</summary>


For example, your index page is an object named `index.html`. Depending on the structure of the requested URL, VK Object Storage will process the request differently.

- When accessing the home page, for example `https://<BUCKET_NAME>.hb-website.<ENDPOINT_HOSTNAME>` or `https://<BUCKET_NAME>.hb-website.<ENDPOINT_HOSTNAME>/`, the content of the object with the key `index.html` will be loaded.
- If the path in the URL ends with `/`, the content of the object with the key `<SUFFIX>index.html` will be loaded. For example, when accessing `https://<BUCKET_NAME>.hb-website.<ENDPOINT_HOSTNAME>/images/photos/`, `<SUFFIX>` has the value `images/photos/`. As a result, the content of the object with the key `images/photos/index.html` will be loaded.
- If the path in the URL does not end with `/`, the link is first interpreted as a request to a specific object and VK Object Storage will try to return its content. If such an object does not exist, a redirection to the path with a trailing `/` will be performed. For example, when accessing `https://<BUCKET_NAME>.hb-website.<ENDPOINT_HOSTNAME>/docs/billing`, the content of the `docs/billing` object will be requested first. If such an object does not exist, the request will be redirected to `https://<BUCKET_NAME>.hb-website.<ENDPOINT_HOSTNAME>/docs/billing/`.
- If the index page cannot be found or there is no access to it, the HTTP error codes `404` and `403` will be returned respectively.
</details>

### Error page configuration parameters {params[number=1.1.2;position=prefix;anchor=s3-concepts-static-site-hosting-errordocument]}

`ErrorDocument` — a configuration element that specifies the error page. It is used together with the `IndexDocument` configuration element, which specifies the [index page](#s3-concepts-static-site-hosting-indexdocument).

For example, when opening a non-existent page, a `404` error will occur. Instead of the non-existent page, the content of the specified object, for example `errordoc/file.html`, will be loaded.

Compatibility of `ErrorDocument` with other configuration elements:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Configuration element</th>
<th class="tableblock halign-left valign-top">Compatibility</th>
<th class="tableblock halign-left valign-top">Functionality</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IndexDocument`
(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Index page](#s3-concepts-static-site-hosting-indexdocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RoutingRules`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Redirection rules](#s3-concepts-static-site-hosting-routingrules)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RedirectAllRequestsTo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Unconditional redirection](#s3-concepts-static-site-hosting-redirectallrequeststo)</p></td>
</tr>
</tbody>
</table>

`ErrorDocument` parameters:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`ErrorDocument` — an element of the `object` format.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The full key of the error page object.

Format: `string`.

For an HTTP response `4XX` for which there is no [redirection rule](#s3-concepts-static-site-hosting-routingrules) in `RoutingRules`, the content from the object with the specified key will be loaded. No redirection is performed.

Full path: `ErrorDocument` → `Key`</p></td>
</tr>
</tbody>
</table>

### Redirection rules configuration parameters {params[number=1.1.3;position=prefix;anchor=s3-concepts-static-site-hosting-routingrules]}

`RoutingRules` — a configuration element that specifies redirection rules. It is used together with the `IndexDocument` configuration element, which specifies the [index page](#s3-concepts-static-site-hosting-indexdocument).

<warn>


When composing the configuration, avoid rules capable of forming an infinite redirection loop. For example, after redirection by the rule `RoutingRules[1]`, the new request satisfies the `Condition` from `RoutingRules[2]`, which redirects to the original address matching the `Condition` from `RoutingRules[1]`.

</warn>

Compatibility of `RoutingRules` with other configuration elements:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Configuration element</th>
<th class="tableblock halign-left valign-top">Compatibility</th>
<th class="tableblock halign-left valign-top">Functionality</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IndexDocument`
(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Index page](#s3-concepts-static-site-hosting-indexdocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ErrorDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Error page](#s3-concepts-static-site-hosting-errordocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RedirectAllRequestsTo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Unconditional redirection](#s3-concepts-static-site-hosting-redirectallrequeststo)</p></td>
</tr>
</tbody>
</table>

`RoutingRules` parameters:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 72.7273%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`RoutingRules` — redirection rules in the `array` format:
- Each element of the `RoutingRules[i]` array is a separate rule in the `object` format, which specifies the `Condition` and the `Redirect` parameters.
- The rules are applied in the order in which they are specified in the `RoutingRules` array.
- If a rule has triggered, a new request is formed, to which the `RoutingRules` rules are also applied</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Condition`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The conditions for the rule to trigger, in the `object` format.

If no condition is specified, the redirection will trigger for all requests.

Full path: `RoutingRules[i]` → `Condition`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HttpErrorCodeReturnedEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The error code in the `4XX` or `5XX` format at which the rule triggers.

If used together with `KeyPrefixEquals`, the rule will trigger only when both conditions are met.

Format: `string`.

Upon receiving an HTTP response with the specified error code, the rule specified in `RoutingRules[i]` → `Redirect` triggers.

Full path: `RoutingRules[i]` → `Condition` → `HttpErrorCodeReturnedEquals`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`KeyPrefixEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The key prefix of the requested object. If a full key is specified, the rule will apply only to that object.

If used together with `HttpErrorCodeReturnedEquals`, the rule will trigger only when both conditions are met.

Format: `string`.

When opening a page with the specified key or prefix, the rule specified in `RoutingRules[i]` → `Redirect` triggers.

Full path: `RoutingRules[i]` → `Condition` → `KeyPrefixEquals`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Redirect`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Specifies the redirection settings in the `object` format.

Full path: `RoutingRules[i]` → `Redirect`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HostName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the host to which the redirection will be performed.

Format: `string`.

Can be used together with other `Redirect` parameters.

If the value is not specified, the host name will not be changed.

Full path: `RoutingRules[i]` → `Redirect` → `HostName`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HttpRedirectCode`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The HTTP code in the `3XX` format that will be returned upon redirection.

Format: `string`.

If the value is not specified, the default response code `301` is used.

Can be used together with other `Redirect` parameters.

Full path: `RoutingRules[i]` → `Redirect` → `HttpRedirectCode`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Protocol`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Specified when the protocol needs to be changed.

Format: `string`.

Possible values: `http`, `https`.

Can be used together with other `Redirect` parameters.

Full path: `RoutingRules[i]` → `Redirect` → `Protocol`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ReplaceKeyPrefixWith`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The object key prefix to replace the prefix of the requested object with.

Format: `string`.

If an empty string is specified, the new request will have no prefix.

Usually used together with `RoutingRules[i]` → `Condition` → `KeyPrefixEquals` to redirect a group of objects from one prefix to another.

Can be used together with the `HostName`, `HttpRedirectCode` and `Protocol` parameters.

Incompatible with the `ReplaceKeyWith` parameter.

Full path: `RoutingRules[i]` → `Redirect` → `ReplaceKeyPrefixWith`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ReplaceKeyWith`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The key of the object to redirect to.

Format: `string`.

Can be used together with the `HostName`, `HttpRedirectCode` and `Protocol` parameters.

Incompatible with the `ReplaceKeyPrefixWith` parameter.

Full path: `RoutingRules[i]` → `Redirect` → `ReplaceKeyWith`</p></td>
</tr>
</tbody>
</table>

### Unconditional redirection configuration parameters {params[number=1.1.4;position=prefix;anchor=s3-concepts-static-site-hosting-redirectallrequeststo]}

`RedirectAllRequestsTo` — a configuration element that specifies unconditional redirection rules for all website requests.

<info>



Unconditional redirection can also work with an empty bucket.

</info>

Compatibility of `RedirectAllRequestsTo` with other configuration elements:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Configuration element</th>
<th class="tableblock halign-left valign-top">Compatibility</th>
<th class="tableblock halign-left valign-top">Functionality</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IndexDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Index page](#s3-concepts-static-site-hosting-indexdocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ErrorDocument`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Error page](#s3-concepts-static-site-hosting-errordocument)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RoutingRules`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Redirection rules](#s3-concepts-static-site-hosting-routingrules)</p></td>
</tr>
</tbody>
</table>

`RedirectAllRequestsTo` parameters:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">`RedirectAllRequestsTo` — an element of the `object` format that specifies unconditional redirection rules for all website requests</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HostName`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the host to which the redirection will be performed. Required parameter.

Format: `string`.

Can be used together with `Protocol`.

Full path: `RedirectAllRequestsTo` → `HostName`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Protocol`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Specified when the protocol needs to be changed.

Format: `string`.

Possible values: `http`, `https`.

Can be used together with `HostName`.

Full path: `RedirectAllRequestsTo` → `Protocol`</p></td>
</tr>
</tbody>
</table>

## Configuration examples {params[number=1.2;position=prefix;anchor=s3-concepts-static-site-hosting-examples]}

Some parameters are incompatible with each other, so the number of their combinations is limited.

- Only the [index page](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        }
    }
    ```

- The [index page](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument` and the [error page](#s3-concepts-static-site-hosting-errordocument) `ErrorDocument`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        },
        "ErrorDocument": {
        "Key": "error.html"
        }
    }
    ```

- The [index page](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument` and the [redirection rules](#s3-concepts-static-site-hosting-routingrules) `RoutingRules`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        },
        "RoutingRules": [
        {
            "Condition": {
            "KeyPrefixEquals": "docs/"
            },
            "Redirect": {
            "ReplaceKeyPrefixWith": "documents/",
            "HttpRedirectCode": "301"
            }
        }
        ]
    }
    ```

    In this example, all requests with the `docs/` prefix will be redirected to `documents/` and return the HTTP response code `301`.

- The [index page](#s3-concepts-static-site-hosting-indexdocument) `IndexDocument`, the [error page](#s3-concepts-static-site-hosting-errordocument) `ErrorDocument` and the [redirection rules](#s3-concepts-static-site-hosting-routingrules) `RoutingRules`:

    ```json
    {
        "IndexDocument": {
        "Suffix": "index.html"
        },
        "ErrorDocument": {
        "Key": "error.html"
        },
        "RoutingRules": [
        {
            "Condition": {
            "HttpErrorCodeReturnedEquals": "404"
            },
            "Redirect": {
            "ReplaceKeyWith": "index.html",
            "HttpRedirectCode": "302"
            }
        }
        ]
    }
    ```

    In this example, upon an HTTP `404` error, the request is redirected to `index.html`; for other errors, the content of `error.html` is returned.

- [Unconditional redirection](#s3-concepts-static-site-hosting-redirectallrequeststo) `RedirectAllRequestsTo` for all requests:

    ```json
    {
        "RedirectAllRequestsTo": {
        "HostName": "example.com",
        "Protocol": "https"
        }
    }
    ```

    In this example, all requests are redirected to `example.com` via the `https` protocol. The response always returns the code `301`.