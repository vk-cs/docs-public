# Set up billing and balance alerts {params[number=1;position=prefix;anchor=onboarding-billing-settings]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Setting up billing will help you manage your project [balance](../../../../intro/billing/concepts/balance#billing-balance), track deposits and expenses.

After completing all the steps in this guide, you will top up your project account for the first time.


## Preparatory steps

1. Learn the cost of VK Cloud services:

   1. Review the [price list](https://cloud.vk.com/pricelist/).
   1. Review the articles about payment specifics for the services you need. Such articles are called "Tariffication" and are located in the documentation for the service in question. For example, the [tariffication article](/en/computing/iaas/tariffication#iaas-tariffication) for the Cloud Servers service.
   1. Use the [calculator](https://cloud.vk.com/pricing) to estimate the cost of the configuration you need.

1. Review the list of [reporting documents](/en/intro/billing/concepts/report#billing-report) that the platform provides to individuals and legal entities.

## 1. Check the project balance

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Click the username in the page header, and select **Balance and payments** from the drop-down list.

   The page shows the account balance and the project's bonus balance.

   The bonus balance shows the welcome [bonuses](/en/intro/billing/concepts/balance#billing-balance-bonuses) credited after [registering](/en/intro/onboarding/account) a new account in VK Cloud.

   <err>

   
   Welcome bonuses that are not spent on paying for services expire 60 calendar days after account registration.
   

   </err>

For more about the balance, see the article [Managing the project balance](/en/intro/billing/instructions/payment#billing-payment).

## 2. Top up the account with an initial amount

<tabs>
<tablist>
<tab>For individuals</tab>
<tab>For organizations and entrepreneurs</tab>
</tablist>
<tabpanel>



1. Click the **Top up balance** button.
1. [Top up](/en/intro/billing/instructions/payment#billing-payment-balance-charge) the project's account using a [method](/en/intro/billing/concepts/payment-methods#billing-payment-methods) convenient for you.

</tabpanel>
<tabpanel>


1. Generate an invoice for the required amount:

   1. Click the **Top up balance** button.
   1. In the window that opens, specify the top-up amount.
   1. Select the **Bank transfer** option and click the **Continue** button.

      An invoice for the specified amount will be automatically generated and downloaded to your computer.
   
1. Pay the invoice by bank transfer.

   Crediting the funds may take up to three banking days.

</tabpanel>
</tabs>

Funds are debited from the account as paid resources are used. If the project balance goes negative, it will be [frozen](/en/tools-for-using-services/account/concepts/projects#projects-auto-freeze).

## 3. (Optional) Configure spending notifications


You can set a monthly spending limit for each of your projects. When the amount of spending in the current calendar month exceeds the specified limit, VK Cloud will send a notification to the project owner's email.

To configure a spending limit and notifications for a project:

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.


1. Open the balance page using one of the options:

    - Click the username in the page header and select the **Balance and payments** option.
    - Go to the **Balance** page by clicking ![balance](/en/intro/billing/assets/balance.svg "inline") in the page header.

1. On the balance page, go to the **Limits** tab.

   A list of all projects in which your [role](/en/access/iam/concepts/roles-reference#iam-roles-reference) is owner or super administrator will be displayed.

1. Click the ![Settings](/en/assets/filter_icon.svg "inline") icon in the row of the desired project.

   The limit settings window will open.

1. Enable the **Notify on spending overrun** option.
1. Specify the limit value (from `1` to `999999999` in the project's currency) and click the **Save changes** button.


## What's next? {params[number=1.1;position=prefix;anchor=onboarding-billing-settings-next]}

Now all VK Cloud services are available to you. Continue exploring the platform and start working with them:

- [Cloud Servers: create your first virtual machine](../../quick-start/create-vm#onboarding-create-vm).
- [Cloud Network: create a virtual network and configure a security group](../../quick-start/create-network#onboarding-create-network).
- [VK Object Storage: create a bucket in object storage and upload data to it](../../quick-start/create-bucket#onboarding-create-bucket).
- [Cloud Databases: create your first managed database](../../quick-start/db-create#onboarding-db-create).