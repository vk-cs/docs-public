


<info>


This article was translated with the help of artificial intelligence.

</info>

Marketplace provides an automatic SSL certificate management system for instances of image-based applications. The system is based on the Terraform resource [ivkcs_cert](/en/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_cert).

System capabilities:

- Automatic creation of SSL certificates for domains specified by the provider of an image-based application.
- Placement of SSL certificates and their private keys on the VMs of image-based application instances.
- Configuring access permissions for SSL certificate files and their private keys.
- Secure storage of SSL certificate private keys.
- Automatic renewal of SSL certificates before they expire.
- Execution of custom scripts after an SSL certificate is renewed.

The system covers all stages of the SSL certificate lifecycle:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Lifecycle stage</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Certificate status</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Creation</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The system requests an SSL certificate from the certificate authority</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`INITIAL`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Validation request</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The system asks the provider to confirm domain ownership</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`REQUEST_VALIDATION`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Waiting for validation</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The system waits for confirmation from the provider</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WAIT_VALIDATION`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Placement and usage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">When deploying an instance of an image-based application, the system saves the SSL certificate and its key on the instance VM in the directory specified by the provider. The certificate is ready for use</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READY`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Monitoring</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The system tracks the SSL certificate expiration date</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READY` or `EXPIRE_SOON`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Renewal</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The system renews the SSL certificate 30 days before its expiration date. After the renewal, the system runs a custom script if specified by the provider</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RENEW`</p></td>
</tr>
</tbody>
</table>

In case of an error during creation or renewal, the SSL certificate transitions to the `FAILED` status.

The [SSL certificate usage guide](/en/tools-for-using-services/vendor-account/how-to-guides/ssl-cert-usage) shows how to integrate the SSL certificate management system into an image-based application.