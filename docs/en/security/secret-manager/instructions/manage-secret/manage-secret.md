# Secret management {params[number=1;position=prefix;anchor=sm-manage-secret]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<info>



To gain access to the service, contact [technical support](/en/contacts).

</info>

## Viewing the list of secrets {params[number=1.1;position=prefix;anchor=sm-manage-list]}

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Secret Manager** section. A page will open with the list of all secrets created in the project.

</tabpanel>
</tabs>

## Creating a secret {params[number=1.2;position=prefix;anchor=sm-manage-create]}

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Secret Manager** section.
1. Click **Create**.
1. Fill in the **Name** field.
1. (Optional) Fill in the **Description** field.
1. Set the secret **Identifier** following the naming rules.

    - It can contain only digits, Latin letters, and the symbols `-`, `_`, `.` and ``/``.
    - It must be unique among all secrets in the project.

1. In the **Data configuration** block, specify one or more key/value pairs.

    - **Key** — a unique pair identifier, set manually.
    - **Value** — a string with sensitive data. Fill in the field manually or click **Generate** to configure automatic filling.

        - **Number of characters** — the length of the data string.
        - **Character usage** — which characters the sequence is generated from. Several types can be selected:

            - `Uppercase Latin letters (A-Z)`,
            - `Lowercase Latin letters (a-z)`,
            - `Digits from 0 to 9`,
            - `Special characters`.
            
                The following special characters are supported: `!`, `"`, `#`, `$`, `%`, `&`,`'`, `(`, `)`, `*`, `+`, `,`, `-`, `.`,`/`,`:`, `;`, `<`, `=`, `>`, `?`, `@`, `[`,`\`, `]`, `^`, `_`, `` ` ``, `{`,`|`, `}`, `~`.

        After configuring the parameters, click **Generate**. The **Value** field will display a random set of characters generated automatically without user intervention.

    If you need to add several key/value pairs, click **Add key**.

1. If necessary, disable the **Deletion protection** option. It is enabled by default.
1. Click **Create**.

</tabpanel>
</tabs>

## Viewing secret information {params[number=1.3;position=prefix;anchor=sm-manage-view]}

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Secret Manager** section.
1. In the list of secrets, click the name of the desired secret. The secret card will open on the **General information** tab.

</tabpanel>
</tabs>

## Editing secret parameters {params[number=1.4;position=prefix;anchor=sm-manage-edit]}

Only the secret parameters can be edited. To update the secret content, [create](../versions#sm-versions-create) a new version.

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Secret Manager** section.
1. Open the editing window in one of the following ways.

    - From the list of secrets:

        1. In the list of secrets, click ![ ](../../../../assets/more-icon.svg "inline") for the desired secret.
        1. Select **Edit**.

    - On the secret page:

        1. In the list of secrets, click the name of the desired secret.
        1. On the secret page, click **Edit**.

1. Make the necessary changes.
1. Click **Save**.

</tabpanel>
</tabs>

## Deleting a secret {params[number=1.5;position=prefix;anchor=sm-manage-delete]}

<warn>


Before deleting a secret, [remove](#sm-manage-edit) the deletion protection.

</warn>

<tabs>
<tablist>
<tab>Personal account</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services** → **Secret Manager** section.
1. Delete the secret in one of the following ways.

    - From the list of secrets:

        1. In the list of secrets, click ![ ](../../../../assets/more-icon.svg "inline") for the desired secret.
        1. Select **Delete** and confirm the action.

    - On the secret page:

        1. In the list of secrets, click the name of the desired secret.
        1. On the secret page, click ![ ](../../../../assets/more-icon.svg "inline").
        1. Select **Delete** and confirm the action.

</tabpanel>
</tabs>