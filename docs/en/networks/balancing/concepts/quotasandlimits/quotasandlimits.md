# Quotas and limits {params[number=1;position=prefix;anchor=balancing-concepts-quotasandlimits]}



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



Below are the quotas and limits for balancers in the Load Balancing service.



<!-- Kubernetes containers -->


<!--Networks-->



## Load balancers {params[number=1.1;position=prefix;anchor=quotasandlimits-nets-balancers]}

<tabs>
<tablist>
<tab>Octavia</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of load balancers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Octavia load balancers**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `load_balancers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of balancing rules per load balancer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs. via management console, 30 pcs. via CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

You can exceed the limit on the number of balancing rules per load balancer (10 pcs.) without approval from a manager. To do this, create the rules using the OpenStack CLI. For stable operation, we do not recommend using more than 30 rules per load balancer.

The **Neutron load balancers** quota, which is displayed in the management console, is not used.


<!--Cloud Backup-->


<!--S3-->

