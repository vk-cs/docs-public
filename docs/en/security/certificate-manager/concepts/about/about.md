# About the service {params[number=1;position=prefix;anchor=cm-about]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Certificate Manager is a service for centralized storage of [certificates](#cm-about-certificates) in a secure and isolated VK Cloud environment.

The service allows you to store TLS certificates in one place with keys and secrets, track their validity period, and export them for installation in applications and services. Certificate Manager only stores certificates: it does not issue, revoke, or renew them.

Certificate Manager is available in projects where KMS is activated, and you do not need to enable it separately. Access rights to certificates are shared with the Secret Manager and Key Manager services. For details, see [Access management](../iam-access#cm-concepts-iam). Actions with certificates, including exporting a private key, are recorded in [Cloud Audit](/en/monitoring-services/event-log).

## Certificates {params[number=1.1;position=prefix;anchor=cm-about-certificates]}

A _certificate_ is a root or intermediate TLS certificate of a certificate authority (CA). End-entity (leaf) certificates, for example, a website certificate, are not supported.

Along with a certificate, you can store:

- _Certificate chain_: certificates of issuers that link the certificate to the root one.
- _Private key_: an RSA, ECDSA, or Ed25519 key without password protection. The private key is not displayed in the management console, you can only export it.

Requirements for the uploaded data:

- The format is PEM, the file extension is `.pem`, `.crt`, or `.key`.
- The request size is no more than 22 MiB.
- The validity period of the certificate has already started.

For each certificate, the subject, issuer, serial number, checksum, validity start and end dates, and date of addition are displayed, as well as the [validity status](#cm-about-validity) and [availability status](#cm-about-availability).

You can [manage](../../instructions/manage-certificate#cm-manage-certificate) certificates via the VK Cloud management console.

## Validity period {params[number=1.2;position=prefix;anchor=cm-about-validity]}

The validity status is calculated based on the certificate expiration date.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Status</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Valid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">More than 14 days remain until the validity period ends</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiring`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">14 days or less remain until the validity period ends. The number of remaining days is displayed, for example, `Expires in 5 d.`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The validity period has ended. If it ended more than a day ago, the number of days that have passed is displayed, for example, `Expired 3 d. ago`</p></td>
</tr>
</tbody>
</table>

There are no other notifications about the end of the validity period. To keep using the certificate, issue a new one in your certificate authority and [add](../../instructions/manage-certificate#cm-certificate-add) it to the manager.

## Availability status {params[number=1.3;position=prefix;anchor=cm-about-availability]}

The availability status shows whether you can view and export the certificate.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Status</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Active`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The certificate is saved. Viewing and export are available</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`In progress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The certificate is being processed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Deleting`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The certificate is being deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Error`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The certificate could not be saved</p></td>
</tr>
</tbody>
</table>

In all statuses except `Active`, you cannot view or export the contents of the certificate and certificate chain. Certificate information (metadata) is available in any status.

## Errors when adding a certificate {params[number=1.4;position=prefix;anchor=cm-about-errors]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Message</th>
<th class="tableblock halign-left valign-top">What to do</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Only certificate authority (CA) certificates can be imported`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Upload a root or intermediate CA certificate</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`The key does not match the attached certificate`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Upload the private key that belongs to the certificate from the **Certificate** block</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`The key is password-protected. Remove the password.`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Remove the password from the private key, for example, using the `openssl pkey -in <ENCRYPTED_KEY> -out <DECRYPTED_KEY>` command, and upload the key again</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`The "Certificate" field must contain the bottom certificate of the chain...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Move the issuer certificates to the **Certificate chain** block or upload the entire chain to the **Certificate** block</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`The certificates do not form a single chain...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Remove the certificates that are not linked to the rest from the chain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`The certificate validity period has not started yet...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Upload the certificate after its validity start date</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`The request size exceeds 22 MiB...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Reduce the amount of uploaded data</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`A certificate with this name already exists`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Specify a different certificate name</p></td>
</tr>
</tbody>
</table>
