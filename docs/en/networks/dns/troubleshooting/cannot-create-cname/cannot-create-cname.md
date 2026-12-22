# Failed to create a CNAME record for the root domain {params[number=1;position=prefix;anchor=dns-cannot-create-cname]}



<info>


This article was translated with the help of artificial intelligence.

</info>

When attempting to create a CNAME record for the root domain (second-level domain), an error occurs. According to DNS standards (RFC), a CNAME record cannot be created for the root domain (APEX, for example, `example.com`), only for subdomains (`www.example.com`).

### Solution {params[anchor=dns-cannot-create-cname-decision]}

For the root domain, use an ALIAS (or ANAME) record if your DNS provider supports it. DNS from VK Cloud supports creating ALIAS records for such scenarios.