# Frequently asked questions {params[number=1;position=prefix;anchor=balancing-faq]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<details>
<summary>How do I get load balancer logs?</summary>


To get balancer logs, contact [technical support](/en/contacts).

By default, balancer logs are not collected, but upon a prior request, logging can be enabled for a limited time to analyze issues.
</details>

<details>
<summary>What should I do if an incorrect network was specified when creating a balancer?</summary>


[Delete](../../../networks/balancing/instructions/manage-lb#balancing-manage-lb-delete) the balancer and [add](../../../networks/balancing/instructions/manage-lb#balancing-manage-lb-add) it again. A network can only be specified when creating a balancer; after that, it cannot be changed.
</details>

<details>
<summary>What balancing methods are used in VK Cloud?</summary>



VK Cloud supports three balancing methods:

- `LEAST_CONNECTIONS` — the backend with the fewest established connections is used.
- `ROUND_ROBIN` — all backends are iterated through sequentially.
- `SOURCE_IP` — a backend is selected randomly and assigned to the session for a specific client IP address.

The balancing method is selected when [adding a balancing rule](../../../networks/balancing/instructions/manage-rules#balancing-manage-rules) in the management console.
</details>

<details>
<summary>Does VK Cloud have a balancing method similar to the IP-hash method?</summary>


Yes, a similar balancing method is `SOURCE_IP`. In this method, the server handling the request is selected arbitrarily and pinned to a session for a specific client IP address.
</details>

<details>
<summary>How do I set timeouts for a balancer?</summary>


Timeouts for a balancer are set when [adding a balancing rule](../../../networks/balancing/instructions/manage-rules#balancing-manage-rules-add) in the management console or using OpenStack CLI. A balancing rule can also be added when creating a balancer.
</details>

<details>
<summary>What do the balancer timeout parameters mean?</summary>


- **Client data** — client inactivity timeout.
- **Member connect** — timeout for establishing a connection between the balancer and the server.
- **Member data** — server inactivity timeout.
- **TCP inspect** — timeout for waiting for additional TCP packets to inspect the content.
</details>

<details>
<summary>Can I connect a 10 Gbit/s balancer?</summary>


For highly loaded systems of 10 Gbit/s and above, a dedicated balancer with an individual configuration template (_flavor_) is required. For more details, see the article [Creating a load balancer with an individual configuration template](/en/networks/balancing/how-to-guides/private-flavor).
</details>