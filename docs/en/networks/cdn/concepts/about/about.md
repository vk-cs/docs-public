## How CDN works {params[anchor=cdn-about-principle]}

CDN (Content Delivery Network) is a network of geographically distributed caching servers for content distribution.

When using a CDN, content is delivered from the CDN server closest to the user. If the necessary content is not on this server, CDN requests it from the origin servers or neighboring CDN servers. When the CDN server gets the data, the server caches it for a while. The CDN service of VK Cloud also provides the option of [preloading content](../../instructions/manage-cdn/content-settings#cdn-content-settings-cache-filling) onto CDN servers, which further reduces the load of origin servers.

The CDN service helps:

- To increase the speed and reliability of content delivery.

  Without CDN, users located far from the origin servers may have difficulties in accessing content. For example, there might be slow or unstable connection with these servers.

- To reduce the load of origin servers. There is also the capability to handle increased demand when content is requested by a lot of users.

  Without CDN, all users would send their requests to the origin servers, creating a significant load of these servers. CDN allows to transfer this load to the CDN servers and distribute it among them.

<img src="./assets/cdn-scheme.png" alt="CDN Operation Diagram" class="pp-img--align-left pp-img-noBorder" />

## CDN VK Cloud opportunities {params[anchor=cdn-about-scope]}

- Over 46 points of presence in Europe, CIS, North and South America.
- More than 200 caching CDN servers.
- Over 700 peering partners.
- Network capacity exceeding 12 Tbps.

<info>



Confirm your phone number to access the service. If your [role](/en/access/iam/concepts/rolesandpermissions) has access to the CDN service, but it is not displayed in your management console, confirm your phone number via [technical support](mailto:support@mcs.mail.ru).

</info>