<details>
<summary>Where are the CDN points of presence?</summary>


<details>
<summary>The CDN points of presence in Russia</summary>


- Aksai
- Angarsk
- Voronezh
- Ekaterinburg
- Kazan
- Krasnodar
- Krasnoyarsk
- Moscow
- Nizhny Novgorod
- Novosibirsk
- Petrozavodsk
- Pskov
- Saint Petersburg
- Samara
- Khabarovsk
- Chelyabinsk
</details>

<details>
<summary>The CDN points of presence outside Russia</summary>


- Almaty
- Amsterdam
- Ashburn
- Ashgabat
- Bishkek
- Hong Kong
- Dushanbe
- Minsk
- Sao Paulo
- Singapore
- Sukhum
- Tashkent
- Frankfurt
</details>
</details>

<details>
<summary>Is it possible to enable WAF and DDoS protection?</summary>


Yes, it is. Contact [technical support](mailto:support@mcs.mail.ru) to make an application for connection.
</details>

<details>
<summary>Is it possible to protect content using Secure token?</summary>


Yes, it is. Contact [technical support](mailto:support@mcs.mail.ru) to make an application for enabling and setting up Secure token.
</details>

<details>
<summary>Can I use HTTP/2 protocol?</summary>


CDN servers have HTTP/2 enabled by default. If the origin servers do not support HTTP/2, they will deliver the content using a supported protocol (for example, HTTP/1.1). In this case, the browser combines all received content into a single page, even if it is received via different protocols. Read more about [HTTP/2 support](../concepts/http2-support).
</details>

<details>
<summary>Can I deal with CDN via API?</summary>


You can find endpoints for managing and monitoring CDN resources in the [API help](/en/tools-for-using-services/api/api-spec/api-cdn) section.
</details>

<details>
<summary>Is it possible to add rewrite rules and provide access to raw logs?</summary>


Unfortunately, this option is not provided.
</details>

<details>
<summary>Can I get CDN statistics?</summary>


Read about getting statistics in the [Statistics] section(/en/networks/cdn/monitoring).
</details>

<details>
<summary>Why do I not have access to the CDN service?</summary>


Not all user roles have access to the CDN service. If you were invited to a project, check the access for your [role](/en/access/iam/concepts/rolesandpermissions).

If your role has permissions to work in the CDN service, but the service is unavailable, contact [technical support](mailto:support@mcs.mail.ru).
</details>

<details>
<summary>CDN resource is paused. How do I resume content delivery?</summary>


Enable the [Content delivery to end users](../instructions/manage-cdn/enable-cdn#cdn-enable-cdn) option in the CDN resource settings. Once enabled, the resource switches to the `Active` state, and content is delivered to consumers.
</details>

<details>
<summary>How to get the list of CDN IP addresses?</summary>


You can get the current list of CDN IP addresses using the [CDN PoP servers API](https://api.lk.cdn.megafon.ru/cdn/public_ips_list).
</details>

<details>
<summary>Why are the OPTIONS, DELETE, POST, PUT, or PATCH methods unavailable in the CDN settings?</summary>


By default, only the `GET` and `HEAD` methods can be [configured](../instructions/manage-cdn/http-headers#cdn-security-allowed-http) for a CDN resource. To unlock the `OPTIONS`, `DELETE`, `POST`, `PUT`, or `PATCH` methods, contact [technical support](mailto:support@mcs.mail.ru).
</details>
