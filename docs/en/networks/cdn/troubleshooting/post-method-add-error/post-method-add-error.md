# Error when adding POST to the list of allowed methods {params[number=1;position=prefix;anchor=vnet-port-unavailability]}



<info>


This article was translated with the help of artificial intelligence.

</info>

An error occurs when adding POST to the list of allowed HTTP methods. The POST method is generally not cacheable and is often excluded from the lists of allowed methods for CDN caching.

### Solution {params[anchor=vnet-port-unavailability-decision]}

If you are configuring the list of methods that are proxied to the origin, the POST method cannot be added to the caching settings.