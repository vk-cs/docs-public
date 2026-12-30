# Cross-domain requests (CORS) {params[number=1;position=prefix;anchor=s3-concepts-cors]}



<info>


This article was translated with the help of artificial intelligence.

</info>

CORS (Cross-Origin Resource Sharing) is a mechanism that allows defining rules for handling cross-domain requests. By default, browsers block access if a web application hosted in one domain calls an API for a source located in another domain. This is done to prevent unauthorized access to resources. Thanks to CORS support in the VK Object Storage service, you can bypass this restriction and selectively allow access to your buckets for client web applications hosted in other domains.

You can enable the CORS mechanism for a bucket in two ways:

- [Set](../../../instructions/access-management/cors#s3-instructions-cors-add) each CORS rule individually in the personal dashboard.
- [Upload an XML configuration](../../../api/cors#api-spec-s3-cors-request-body) of all CORS rules at once using the API.

<warn>


When using the second method, the existing CORS configuration is overwritten. This means that rules previously added in the personal dashboard will be lost.

</warn>

Each bucket has its own CORS rules configured, which specify the following parameters:

- `AllowedOrigins` — domains from which requests to the bucket are allowed.
- `AllowedMethods` — HTTP methods allowed in requests.
- (Optional) `MaxAgeSeconds` — time in seconds during which the user's browser can cache the results of a [preflight request](#s3-concepts-cors-request).
- (Optional) `AllowedHeaders` — headers allowed in requests.
- (Optional) `ExposeHeaders` — headers that will be available to the user in the response to a request.

## Features of CORS requests {params[number=1.1;position=prefix;anchor=s3-concepts-cors-request]}

A CORS request is an HTTP request containing the `Origin` header. This header specifies the domain of the request initiator. If a CORS request may lead to data modification, it is considered unsafe and is executed in two stages:

- A preflight request, which checks the CORS restrictions for the requested resource.
- The main request, aimed at retrieving the resource.

The preflight request uses the `OPTIONS` method and contains the parameters of the main request: headers, HTTP method, and domain (`Origin`).

When VK Object Storage receives a preflight request from a browser, it analyzes the CORS configuration for the requested bucket and can accept or reject the request. For the request to be accepted, the following conditions must be met:

- The domain specified in the `Origin` header must be included in the `AllowedOrigins` list in the bucket's CORS configuration.
- The HTTP method specified in the request must be included in the `AllowedMethods` list in the bucket's CORS configuration.
- The headers specified in the request must match the headers in the `AllowedHeaders` list in the bucket's CORS configuration.

If the preflight request is rejected, the browser blocks sending the main request.

If the preflight request is accepted, VK Object Storage returns information about the bucket's CORS configuration. The browser can store this information in the cache for the period specified in the `MaxAgeSeconds` parameter of the CORS configuration.

Caching responses to preflight requests can significantly improve performance when working with VK Object Storage, as it reduces the number of required requests. When a repeated request is made to the same bucket, a preflight request will not be needed if the bucket's CORS configuration data is already in the browser's cache.