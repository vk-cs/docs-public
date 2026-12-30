# Secret version management {params[number=1;position=prefix;anchor=sm-versions]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<info>



To get access to the service, contact [technical support](/en/contacts).

</info>

## Creating a new secret version {params[number=1.1;position=prefix;anchor=sm-versions-create]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services → Secrets Manager** section.
1. In the list of secrets, click the name of the desired secret.
1. Go to the **Version history** tab.
1. Click **Create version**.
1. Specify one or more key/value pairs for the new version:

    - **Key** — a unique identifier of the pair, set manually.
    - **Value** — a string containing sensitive data. Fill in the field manually or click **Generate** to configure automatic filling.

        - **Number of characters** — the length of the data string.
        - **Character usage** — which characters the sequence is generated from. Several types can be selected:

            - `Uppercase Latin letters (A-Z)`,
            - `Lowercase Latin letters (a-z)`,
            `Digits from 0 to 9`,
            - `Special characters`. The following special characters are supported: `!`, `"`, `#`, `$`, `%`, `&`,`'`, `(`, `)`, `*`, `+`, `,`, `-`, `.`,`/`,`:`, `;`, `<`, `=`, `>`, `?`, `@`, `[`,`\`, `]`, `^`, `_`, `` ` ``, `{`,`|`, `}`, `~`.

        After configuring the parameters, click **Generate**. The **Value** field will show a random set of characters generated automatically, without user intervention.

    If you need to add several key/value pairs, click **Add key**.

1. (Optional) Fill in the **Description** field.
1. Click **Create**.

</tabpanel>
</tabs>

## Viewing secret versions {params[number=1.2;position=prefix;anchor=sm-versions-view]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Security services → Secrets Manager** section.
1. In the list of secrets, click the name of the desired secret.
1. Go to the **Version history** tab.
1. Click the number of the desired version. A window with information about the version will open:

    - **Key** — a unique identifier of the pair.
    - **Value** — a string with sensitive data in masked form.

        To view the value, click the ![ ](../../../../assets/eye-icon.svg "inline") icon.

</tabpanel>
</tabs>