# Managing certificates {params[number=1;position=prefix;anchor=cm-manage-certificate]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Viewing the list of certificates {params[number=1.1;position=prefix;anchor=cm-certificate-list]}

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Certificate Manager** section. A list of project certificates will open.
1. (Optional) Find the required certificates:

    - To find a certificate by name or ID, enter a query in the search field.
    - To show certificates with a specific validity status, select it in the **All validity statuses** list.
    - To sort certificates by expiration date, click the **Expiration date** column header.

</tabpanel>
</tabs>

## Adding a certificate {params[number=1.2;position=prefix;anchor=cm-certificate-add]}

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Certificate Manager** section.
1. Click **Add**, or **Add certificate** if there are no certificates in the project yet.
1. Specify the certificate **Name** following the naming rules:

    - the length is from 1 to 64 characters;
    - it can contain only Latin letters, digits, and the `_`, `-`, `.` characters;
    - it must start and end with a letter, a digit, or the `_` character;
    - it must be unique among the project certificates;
    - the `default` name is reserved.

1. (Optional) Fill in the **Description** field. The maximum length is 1024 characters.
1. Add the certificate data. To do this, in the **Certificate** block, click **Upload** and select a method:

    - **Upload file**: drag the file to the window, or click **Select file** and select it on your device.
    - **Paste as text**: paste the contents of the PEM file into the field.

    Then click **Save**.

    You can upload a single PEM file that contains the certificate, chain, and private key to the **Certificate** block. In this case, you do not need to fill in the **Certificate chain** and **Private key** blocks.

1. (Optional) If the chain and the private key are stored in separate files, upload them in the same way to the **Certificate chain** and **Private key** blocks.

    The **Certificate** block must contain the bottom certificate of the chain, and the certificates of its issuers must be in the **Certificate chain** block.

    You can also add a certificate without a private key, but then you will not be able to export the key from the manager.

1. (Optional) The uploaded data is hidden in the block. To check it, open the hidden text in the required block. To replace or delete the data, click ![ ](../../../../assets/more-icon.svg "inline") in the block and select **Replace** or **Delete**.
1. Click **Create**.

The certificate will appear in the list. While it is being processed, its availability status is `In progress`.

</tabpanel>
</tabs>

## Viewing certificate information {params[number=1.3;position=prefix;anchor=cm-certificate-view]}

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Certificate Manager** section.
1. In the list of certificates, click the name of the required certificate. The certificate page will open.
1. (Optional) To view the contents of the certificate or chain in the PEM format, click **View** in the **Certificate** or **Certificate chain** row.

    The private key is not displayed on the certificate page. To get it, [export](#cm-certificate-export) the certificate.

</tabpanel>
</tabs>

## Exporting a certificate {params[number=1.4;position=prefix;anchor=cm-certificate-export]}

You can export only a certificate with the `Active` availability status. The selected parts are saved to your device as a single PEM file.

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Certificate Manager** section.
1. Open the export window using one of the methods.

    - From the list of certificates:

        1. In the list of certificates, click ![ ](../../../../assets/more-icon.svg "inline") for the required certificate.
        1. Select **Export**.

    - On the certificate page:

        1. In the list of certificates, click the name of the required certificate.
        1. On the certificate page, click **Export**.

1. In the **Type** field, select what to export: **Certificate**, **Certificate chain**, **Private key**. You can select several options.

    The **Certificate chain** option is unavailable if the chain was not uploaded with the certificate. The **Private key** option is unavailable if the key was not uploaded, and is not displayed if you do not have permission to export it.

1. Click **Confirm**.

</tabpanel>
</tabs>

## Deleting a certificate {params[number=1.5;position=prefix;anchor=cm-certificate-delete]}

<warn>


A deleted certificate cannot be restored.

</warn>

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Certificate Manager** section.
1. Delete the certificate using one of the methods.

    - From the list of certificates:

        1. In the list of certificates, click ![ ](../../../../assets/more-icon.svg "inline") for the required certificate.
        1. Select **Delete** and confirm the action.

    - On the certificate page:

        1. In the list of certificates, click the name of the required certificate.
        1. On the certificate page, click **Delete** and confirm the action.

</tabpanel>
</tabs>
