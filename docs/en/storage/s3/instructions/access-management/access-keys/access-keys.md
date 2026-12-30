# VK Object Storage Account and Its Access Keys {params[number=1;position=prefix;anchor=s3-instructions-access-keys]}



<info>


This article was translated with the help of artificial intelligence.

</info>

To work with VK Object Storage via AWS CLI, API, and file managers, you need an access key. To obtain a key, create a [VK Object Storage account](#s3-instructions-access-keys-new-account-access-key) to which it will be linked.

<warn>


Keys linked to an account grant access to all of the account's buckets. If you need to grant access to only one bucket or a portion of the objects in it, [add](../bucket-keys#s3-instructions-bucket-keys-add) separate access keys to that bucket.

</warn>

## Creating an Account and an Access Key {params[number=1.1;position=prefix;anchor=s3-instructions-access-keys-new-account-access-key]}


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. Go to the **Object Storage** → **Accounts** section.
1. Click **Add**.
1. Enter the account name:

   - it must start and end with a letter or a digit;
   - it can consist only of Latin letters, digits, and special characters: `.`, `-`, `_`;
   - it must be unique within the project.

1. A window will open containing the key identifier (**Access Key ID**) and the secret key (**Secret Key**). Copy the value of the **Secret Key** field and save it on your device.

<warn>


After the window is closed, the secret key cannot be recovered. If the key is lost, create a new one.

</warn>

## Adding an Access Key to an Existing Account {params[number=1.2;position=prefix;anchor=s3-instructions-access-keys-existing-account-access-key]}

If two keys have already been created for an account, adding new ones is unavailable. [Delete](#s3-instructions-access-keys-delete-access-key) one of the keys to add a new one.


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. Go to the **Object Storage** → **Accounts** section.
1. Add a key in one of the following ways:

   - Click **Add access key** next to the desired account.
   - Click the account name and then click **Add access key**. If no access keys have been created for the account, click **Create key**.

   A window will open containing the key identifier (**Access Key ID**) and the secret key (**Secret Key**).

1. Copy the value of the **Secret Key** field and save it on your device. After the window is closed, the secret key cannot be recovered.

## Deactivating an Access Key {params[number=1.3;position=prefix;anchor=s3-instructions-access-keys-deactivate-access-key]}


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. Go to the **Object Storage** → **Accounts** section.
1. Click the name of the account to which the key is linked.
1. On the opened page, deactivate the desired key.

If a key is deactivated, it cannot be used to access the service. Deactivated keys have no expiration date and can be activated at any time.

## Deleting an Access Key {params[number=1.4;position=prefix;anchor=s3-instructions-access-keys-delete-access-key]}


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. Go to the **Object Storage** → **Accounts** section.
1. Click the name of the account for which you need to delete the access key.
1. On the opened page, select the key you want to delete and click the ![Delete](../../../assets/delete-icon.svg "inline") **Delete** button on the right.
1. Confirm the deletion.

If a key is deleted, it cannot be used to access the service. Deleted access keys cannot be restored.

## Deleting an Account {params[number=1.5;position=prefix;anchor=s3-instructions-access-keys-delete-account]}

This is a group operation: if necessary, you can delete multiple accounts at once by selecting them using checkboxes and clicking the **Delete** button above the list of accounts.

To delete an account and its keys:


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. Go to the **Object Storage** → **Accounts** section.
1. Select the account you want to delete and click the ![Delete](../../../assets/delete-icon.svg "inline") icon on the right.
1. Confirm the deletion.

If an account is deleted, access to the service via its keys will no longer be possible. A deleted account cannot be restored.