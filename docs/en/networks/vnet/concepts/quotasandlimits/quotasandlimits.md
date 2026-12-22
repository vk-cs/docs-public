# Quotas and limits {params[number=1;position=prefix;anchor=vnet-concepts-quotasandlimits]}



<info>


This article was translated with the help of artificial intelligence.

</info>


Quotas are the restrictions applied to the project:

- on the use of virtual computing resources of the platform;
- on the creation of objects in specific services.

Technical limits are restrictions due to the architectural specifics of VK Cloud that cannot be exceeded.

For more information on what quotas and limits in a project are and how to increase them, see the [Quotas and limits](/en/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) section of the project.

<!-- Kubernetes containers -->


<!--Networks-->




<!--Cloud Backup-->


<!--S3-->





<!-- Kubernetes containers -->


<!--Networks-->


The limits in this section are due to operational requirements; they are applied to ensure stable network operation. We do not recommend requesting quotas that exceed the corresponding limits through a manager.

## Networks, subnets, and IP addresses {params[number=1.1;position=prefix;anchor=quotasandlimits-nets-subnets-ips]}

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Increased quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of networks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut networks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of subnets in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut subnets**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of Floating IP addresses</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut IP addresses**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of Anycast IP addresses</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `anycastip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Increased quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of networks in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron networks**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of subnets in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron subnets**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of Floating IP addresses</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron IP addresses**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Even if the quota for the total number of subnets in the project has been increased, we do not recommend creating more than 20 subnets in a single network.



<!--Cloud Backup-->


<!--S3-->





<!-- Kubernetes containers -->


<!--Networks-->




## Other parameters {params[number=1.2;position=prefix;anchor=quotasandlimits-nets-other]}

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Increased quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of routers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut routers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of advanced routers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut routers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of security groups in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut security groups**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of security rules in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut security rules**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of ports in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut ports**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of ports with addresses on the external network in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Sprut ports on external network**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota in management console</th>
<th class="tableblock halign-left valign-top"> Quota in CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Increased quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of routers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron routers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of advanced routers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron routers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of security groups in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron security groups**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of security rules in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron security rules**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of ports in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron ports**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of Neutron ports with addresses on the external network in the project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Neutron ports on external network**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 6 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

<!--Cloud Backup-->


<!--S3-->

