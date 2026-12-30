# Uneven traffic distribution {params[number=1;position=prefix;anchor=vnet-uneven-traffic-distribution]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Uneven traffic distribution may be related to the balancing algorithm.

### Solution {params[anchor=vnet-uneven-traffic-distribution-resolve]}

If the `SOURCE_IP` algorithm is selected, requests from a single client always go to one server. For even distribution, use the `ROUND_ROBIN` or `LEAST_CONNECTIONS` algorithm.