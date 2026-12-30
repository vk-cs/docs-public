# Partner Software Certification {params[number=1;position=prefix;anchor=partners-certification]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Certification is required to verify the technological compatibility of [partners'](../about-partners#start-about-partners) software with the VK cloud ecosystem. Certification helps speed up the integration of a partner's product into the VK Cloud platform, avoiding risks during implementation and operation.

As a result, the partner receives a certificate confirming that the product meets all established compatibility criteria, which can be used in promotional materials.

VK Tech publishes product certificates on a [dedicated page](https://cloud.vk.ru/sertifikatsiya-tekhnologicheskoy-sovmestimosti).

## Software Certification Procedure {params[number=1.1;position=prefix;anchor=partners-certification-order]}

During certification, VK Tech specialists, together with the software vendor's employees, manually test the software product. Certification stages:

1. The software product vendor submits a certification request to VK Tech.
1. The vendor prepares a test bench for testing.
1. The vendor sends a package of documents for the certification request.
1. VK Tech specialists process and analyze the documents, and a decision is made to start certification testing.
1. The vendor sets up the test bench infrastructure for testing.
1. The vendor, together with VK Tech specialists, conducts certification tests. A final protocol is drawn up.
1. VK Tech decides whether the certification tests are passed (or not passed) based on the protocol.
1. If the tests are passed successfully, the vendor receives a software compatibility certificate.

## 1. Submit a Certification Request {params[number=1.2;position=prefix;anchor=partners-certification-request]}

To start the software certification process, fill out [the form](https://cloud.vk.ru/partner/#partners-cert).

A VK Tech employee will contact you to clarify the entered data, agree on the certification timeline, and discuss organizational issues.

## 2. Prepare a Test Bench {params[number=1.3;position=prefix;anchor=partners-certification-stand]}

Certification testing requires a separate project on the VK Cloud platform.

<warn>



Using this project for other purposes is not allowed.

</warn>

<tabs>
<tablist>
<tab>I am not registered in VK Cloud</tab>
<tab>I already have a VK Cloud account</tab>
</tablist>
<tabpanel>



1. [Register](../../../intro/onboarding/account#onboarding-account) on the VK Cloud platform.

   Upon registration, a project is automatically created for all new users. You can use this project for certification testing or [create](../../../tools-for-using-services/account/instructions/project-settings/create#tools-account-project-create) a new one.

1. Get the project [PID](../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view). You will need it when sending the package of documents for certification.

</tabpanel>
<tabpanel>



1. [Create](../../../tools-for-using-services/account/instructions/project-settings/create#tools-account-project-create) a new project.
1. Get the project [PID](../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view).
You will need it when sending the package of documents for certification.

</tabpanel>
</tabs>

## 3. Send a Package of Documents {params[number=1.4;position=prefix;anchor=partners-certification-send-docs]}

Write to [tech-cert@vkteam.ru](mailto:tech-cert@vkteam.ru) or to your partner relations manager and attach a package of documents.

**Required documents:**

* Test program and methodology (TPM) sufficient in scope to confirm technological compatibility. If several products are to be certified, attach a TPM for each product separately.

  If you do not have a ready-made TPM, use our [methodological recommendations](../assets/pmi.pdf "download") for preparing this document.  

  {/cut}

* Description of the solution architecture on the VK Cloud platform ([example](../assets/architecture.pdf "download")).
* Product description.
* PID of the project created for testing.

**Additionally:**

* Specify the numbers of signed NDAs, if any.
* Describe how the product integrates and is used together with other products. This is necessary for auxiliary software (infosec, DLP, etc.).
* Specify the VK Tech products with which compatibility will be confirmed during certification.
* Specify the desired start dates for certification tests. VK Tech does not guarantee that tests will begin exactly within these timeframes, but will make every effort to meet them.

## 4. Wait for the Document Processing Results {params[number=1.5;position=prefix;anchor=partners-certification-wait-docs]}

At this stage, VK Tech specialists review the documents submitted with the certification request. The review includes analysis of the test bench architecture, the completeness of the scenarios described in the TPM, and the product deployment scheme.

Document processing takes at least 5 business days from the moment of receipt.

The document review result can be as follows:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Result</th>
<th class="tableblock halign-left valign-top">Comments</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Document review passed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">If the set of documents is complete and the TPM is sufficient for testing, VK Tech specialists will inform you that the software is admitted to certification</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Document review failed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">If the request is filled out incorrectly or the provided TPM is incomplete, you will receive a notification that the documents need to be revised</p></td>
</tr>
</tbody>
</table>

## 5. Deploy the Infrastructure {params[number=1.6;position=prefix;anchor=partners-certification-deploy]}

After the grant is credited to your test project balance, deploy the software according to the architecture diagrams approved in the TPM. Instructions for creating instances and deploying services are available on the documentation portal, for example:

* [everything about creating a cluster](../../../kubernetes/k8s/instructions#k8s-instructions);
* [everything about virtual machines](../../../computing/iaas/instructions/vm#iaas-vm);
* [everything about virtual desktops](../../../computing/cloud-desktops/instructions#desktops-instructions);
* [everything about virtual networks](../../../networks/vnet/instructions#vnet-instructions).

When the infrastructure is ready, notify your partner relations manager and agree on the date and time of the testing.

## 6. Conduct Certification Testing {params[number=1.7;position=prefix;anchor=partners-certification-test]}

At this stage, you need to test the software according to the approved test methodology.

To oversee the testing on the VK Tech side, a responsible specialist is appointed. Their task is to make sure that the tests being conducted match those approved in the TPM and that the test results are recorded correctly. The specialist may attend the testing remotely via video conferencing.

The test results are recorded in a test protocol in electronic or paper form.

## 7. Wait for the Certification Test Results Evaluation {params[number=1.8;position=prefix;anchor=partners-certification-wait-estimate]}

VK Tech recognizes the conducted tests as successful based on the analysis of the test protocol drawn up during testing. Specialists compare the software metrics obtained during testing with the expected values.

<info>



Certification evaluates only the compatibility of the software product with the VK Cloud services ecosystem. The product's quality, functionality, and usability do not affect the evaluation.

</info>

Possible results of the test protocol analysis:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Conclusion</th>
<th class="tableblock halign-left valign-top">Comments</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">The obtained characteristics match the expected values</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Certification tests are passed successfully, and the software product is awarded the corresponding certificate</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">The obtained characteristics differ from the expected values</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The product is returned to the software vendor for rework</p></td>
</tr>
</tbody>
</table>

## Get a Compatibility Certificate {params[number=1.9;position=prefix;anchor=partners-certification-get]}

If the certification tests are passed successfully, the software product receives a compatibility certificate. The certificate is issued for a specific software version and the corresponding VK Tech service. The certificate has a limited validity period, but VK Tech may extend it.

The compatibility certificate contains the following information:

* a unique identification number;
* the name and legal address of the organization that issued the certificate;
* the name and legal address of the software vendor;
* the full name of the certified software;
* the name under which the software product will be included in the list of VK Cloud services;
* the validity period.

## Delete Unused Resources {params[number=1.10;position=prefix;anchor=partners-certification-delete]}

Running infrastructure consumes computing resources and is billed. If you no longer need the project created for certification testing, [delete](../../../tools-for-using-services/account/instructions/project-settings/manage#project-delete) it.