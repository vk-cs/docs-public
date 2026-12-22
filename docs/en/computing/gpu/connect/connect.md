## Preparatory steps

1. [Register](/en/intro/start/account-registration) with VK Cloud if you have not done so yet.
1. Make sure your account balance is positive and there are enough [quotas](/en/tools-for-using-services/account/concepts/quotasandlimits) to deploy a GPU flavor to your project.

## Connecting a GPU flavor

To start using the Cloud GPU service, leave a request to connect the required flavor on the VK Cloud website or via technical support:


<tabs>
<tablist>
<tab>Technical support</tab>
<tab>VK Cloud website</tab>
</tablist>
<tabpanel>



Write to [technical support](mailto:support@mcs.mail.ru). In your message specify:

- Your [project unique ID (PID)](/en/tools-for-using-services/account/instructions/project-settings/manage#project-pid-view).
- GPU flavor parameters: the required number of CPUs and amount of RAM. Only standard configuration parameters are available, calculated based on the amount of physical resources of the NVIDIA Tesla GPU.

    <details>
    <summary>Example of flavor description</summary>


    ```plaintext
    Model — GPU NVIDIA® Tesla®

    Number of cards — 1

    Operating system — AlmaLinux

    Tariff plan — Monthly

    Disk volume — 10 GB

    Disk type — High-IOPS SSD
    ```

    
    </details>

- (Optional) Whether [quotas](/en/tools-for-using-services/account/instructions/project-settings/quotas#project-view-quotas) should be increased on the project along with adding a GPU flavor.

</tabpanel>
<tabpanel>



1. [Go to](https://cloud.vk.com/en/) the VK Cloud website.
1. Click the **Contact sales** button.
1. Fill in the form. In the **Message** box, specify that you need to connect the Cloud GPU service to your project.
1. Click the **Send** button.

If your request is successfully submitted, a confirmation message will appear.

After reviewing the request, the manager will contact you to clarify details and advise on further steps.

</tabpanel>
</tabs>

