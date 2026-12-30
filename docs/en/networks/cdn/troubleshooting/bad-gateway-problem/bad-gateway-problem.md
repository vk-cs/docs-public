# 502 Error When Accessing a Resource {params[number=1;position=prefix;anchor=vnet-bad-gateway-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When accessing a CDN resource, the `502 Bad Gateway` error occurs.

This error means that the CDN server could not get a correct response from your origin.

### Solution {params[anchor=vnet-bad-gateway-problem-resolve]}

1. Check the availability of the origin from the internet. Make sure that the origin does not restrict access from the IP addresses of the VK Cloud CDN servers. Contact [technical support](/en/contacts) to get the actual list of IP addresses.
1. [Make sure](../../../../networks/cdn/instructions/manage-cdn/origin-settings#cdn-origin-settings-data-source) that the correct IP address or origin domain is specified in the CDN settings. 
1. [Check](../../../../networks/cdn/instructions/manage-cdn/http-headers#cdn-http-headers-add-request) the Host header settings (it must match what your web server expects). 
1. Check the firewall on the origin.

If the problem persists, contact [technical support](/en/contacts).