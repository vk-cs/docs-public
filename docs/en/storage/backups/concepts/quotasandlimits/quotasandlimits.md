# Quotas and limits {params[number=1;position=prefix;anchor=backup-concepts-quotasandlimits]}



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



Below is a list of quotas and limits for the Cloud Backup service.



<!-- Kubernetes containers -->


<!--Networks-->




<!--Cloud Backup-->


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Quota from CLI</th>
<th class="tableblock halign-left valign-top"> Basic quota</th>
<th class="tableblock halign-left valign-top"> Increased quota</th>
<th class="tableblock halign-left valign-top"> Limit</th>
<th class="tableblock halign-left valign-top"> Hard</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of backups</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Number of snapshots</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 pcs.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> not limited</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Size of a single backup</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 320 TB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Total volume of images</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 TB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

The limit on backup size (320 TB) is due to the file size limit in the VK Object Storage service, which is used to store backups. This limit can be increased by contacting a manager by email at [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

<!--S3-->

