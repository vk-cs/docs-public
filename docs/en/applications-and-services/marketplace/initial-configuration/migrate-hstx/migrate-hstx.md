# Migration using Hystax {params[number=1;position=prefix;anchor=marketplace-migrate-hstx]}



<info>


This article was translated with the help of artificial intelligence.

</info>


You can migrate your resources to VK Cloud using the [Hystax Acura — Migration](https://msk.cloud.vk.com/app/services/marketplace/v2/apps/service/71713459-37ca-45db-9523-1cade3c58912/latest/info) service without stopping application operation. You can migrate resources from both virtual and physical platforms.

<details>
<summary>Where can data be migrated from?</summary>


**Supported platforms**: VK Cloud, Yandex Cloud, CROC Cloud, SberCloud, Basis.Cloud, OpenStack, VMware, Amazon Web Services, Google Cloud Platform, Microsoft Azure, Oracle Cloud, Alibaba Cloud, Hyper-V, as well as physical machines.

**Supported applications**: SAP, Microsoft Active Directory, PostgreSQL, Oracle, NGINX, Red Hat Jboss Enterprise, IBM WebSphere, Apache, VMware vSphere, MySQL, MongoDB, Hadoop, Spark.

**Supported operating systems**: Windows, RHEL, CentOS, Debian, Ubuntu, AstraLinux, AltLinux, RED OS. The full list of OSes and their versions available for migration is provided on the [VM creation](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) page in your management console.
</details>

<details>
<summary>Video example of migrating infrastructure from AWS to VK Cloud</summary>


<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_create_vm" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239360&hash=257ea14353b8a426&hd=4" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

As an example, the Hystax Acura — Migration service will be used to migrate the `Ubuntu-MR` VM running Ubuntu 18.04 to VK Cloud.

By using this service, you agree to the license agreements of the [Marketplace](/en/start/legal/offer/private-special-conditions/policy-marketplace) and [Hystax Acura — Migration](https://хст.рф/terms-of-use) services.

## Preparatory steps {params[number=1.1;position=prefix;anchor=includes-migrate-hstx-prepare]}

1. [Register](../../../../intro/onboarding/account#onboarding-account) in VK Cloud.
1. [Set up](../../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on) two-factor authentication (2FA) for the account on whose behalf the migrated infrastructure will be deployed.
1. [Connect](../../../../applications-and-services/marketplace/instructions/pr-instance-add#marketplace-pr-instance-add) the Hystax Acura — Migration service.


   Wait for the installation to complete — an email with a login and password will arrive. The service will be deployed at https://migration.mcs-cloud.ru (the Hystax Acura console).

## 1. Replicate data {params[number=1.2;position=prefix;anchor=includes-migrate-hstx-data-replication]}

1. [Sign in](https://migration.mcs-cloud.ru) to the Hystax Acura console using the login and password you received.
1. Click the **Install replication agents** button.
1. At the **Agent selection** step, select **Linux** and click the **Next** button.
1. At the **Agent settings** step, specify the parameters:

   - **Machines group**: `Default`.
   - **Select target Linux distribution**: `Debian/Ubuntu (.deb package)`.
   - **Snapshot driver deployment type**: `DKMS`.

1. Click the **Next** button.
1. Install the agent on the target VM, following the instructions for the Ubuntu distribution.

   <info>

   
   You can install migration agents on a group of VMs with different OSes via Ansible.
   

   </info>

   <details>
   <summary>Ansible manifest for installing agents</summary>


   ```yaml
   - hosts: all
     vars:
       ansible_ssh_pipelining: true

     tasks:
       - name: Generate URL rpm
         set_fact:
           download_url: "https://{{ acura_host }}/linux_agent/{{ customer_id }}?dist_type=rpm&platform=x64"
           remote_path: /tmp/hlragent.rpm
         when: ansible_os_family == "RedHat"

       - name: Generate URL deb
         set_fact:
           download_url: "https://{{ acura_host }}/linux_agent/{{ customer_id }}?dist_type=deb&platform=x64"
           remote_path: /tmp/hlragent.deb
         when: ansible_os_family == "Debian"

       - name: Download agent
         get_url:
           url: "{{ download_url }}"
           dest: "{{ remote_path }}"
           mode: 0644
           validate_certs: no
           timeout: 300
         become: yes

       - name: Install Linux Replication Agent from rpm package
         yum:
           name: "{{ remote_path }}"
           state: present
         become: yes
         when: ansible_os_family == "RedHat"

       - name: Install Linux Replication Agent from deb package
         apt:
           deb: "{{ remote_path }}"
           state: present
         become: yes
         when: ansible_os_family == "Debian"

       - name: Remove package file
         file:
           path: "{{ remote_path }}"
           state: absent
         become: yes
   ```

   
   </details>

   After the agent is installed, the `Ubuntu-MR` VM will appear on the main page of the Hystax Acura [console](https://migration.mcs-cloud.ru) with the **Discovered** status.

1. Expand the `Ubuntu-MR` VM menu in the **Machines Groups** list and select the **Start Replication** option.
1. Wait for the operation to complete — the VM status will change to **Synced**.

## 2. Create a migration plan {params[number=1.3;position=prefix;anchor=includes-migrate-hstx-migration-plan]}

1. Click the **Create Migration plan** button.
1. In the **Name** field, specify the plan name `MR-plan`.
1. Go to the **Expert** tab and click the **Generate Migration Plan from all machines** button.

   A JSON file with the `Ubuntu-MR` VM migration plan will be generated.

1. Adjust the plan parameters according to the VM migration requirements.

   <details>
   <summary>Example of a migration plan for a single VM</summary>


   This plan describes a single VM and the subnet in which the migrated VM will be deployed.

   ```json
   {
     "devices": {
       "<VM_NAME>": {
         "flavor": "STD3-4-8",
         "availability_zone": "MS1",
         "security_groups": [
           "default",
           "ssh"
         ],
         "id": "a0c733a4-7c2c-f4db-7af3-XXXX",
         "custom_image_metadata": {
           "os_type": "linux",
           "os_distro": "ubuntu18.04",
           "os_version": "18.04",
           "os_admin_user": "admin",
           "os_require_quiesce": "yes",
           "hw_qemu_guest_agent": "yes"
         },
         "ports": [
           {
             "name": "port_0",
             "ip": "10.0.2.15",
             "floating_ip": true,
             "subnet": "subnet_0"
           }
         ],
         "rank": 0
       }
     },
     "subnets": {
       "subnet_0": {
         "subnet_id": "41ffb51d-baf4-4b6c-8517-XXXX",
         "cidr": "10.0.2.0/24"
       }
     }
   }
   ```

   Plan parameters:

   - `<VM_NAME>` — the name to be assigned to the virtual machine in VK Cloud.
   - `flavor` — the name or ID of the [configuration template](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor) for the VM. Check the name using the `openstack flavor list` command.
   
   - `availability_zone` — the name of the [availability zone](/en/start/concepts/architecture#architecture-az) in which the VM will be deployed.
   - `security_groups` — a list of names or IDs of [security groups](../../../../networks/vnet/instructions/secgroups#vnet-secgroups) for `Ubuntu-MR`.
   
   - `id` — the internal ID of the virtual machine generated by Hystax at the previous step.
   - `custom_image_metadata` — custom metadata for the VM:

     - `os_type` — the type of the guest OS.
     - `os_distro` — the name of the OS distribution. Check the name by following the instructions in the [Filling in os_distro and os_version](../../../../computing/iaas/instructions/images/image-metadata#iaas-image-metadata-find-param) section.
     - `os_version` — the OS version. Check the version by following the instructions in the [Filling in os_distro and os_version](../../../../computing/iaas/instructions/images/image-metadata#iaas-image-metadata-find-param) section.
     - `os_admin_user` — the name of the OS user with administrator rights. The password can be set via the [management console](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-password).
     
     - `os_require_quiesce: "yes"` — enables backup support in VK Cloud.
     - `hw_qemu_guest_agent: "yes"` — enables QEMU guest agent support.

   - `ports` — a list of the VM's network interfaces.
   - `rank` — a parameter that determines the launch order of virtual machines if there are several in the migration plan.
   - `subnet_id` — the ID of the subnet in which the VM will be deployed.
   - `cidr` — the subnet address in CIDR format.

   For a detailed description of the parameters, see the official [Hystax Acura](https://hstx.ru/documentation/live-migration/migration-process.html#syntax-of-machine-description) documentation; for a description of custom metadata, see the [Image metatags](../../../../computing/iaas/instructions/images/image-metadata#iaas-image-metadata) section.
   

   
   </details>

1. Click the **Save** button.

## 3. Run the plan {params[number=1.4;position=prefix;anchor=includes-migrate-hstx-launch-plan]}

1. Go to the **Migrate** section.
1. Select the `MR-plan` plan and click the **Next** button.
1. In the **Cloud Site Name** field, specify the value `VK-Cloud-infra` and click the **Run migration** button.

   The migration process will start.

   - If the process completes successfully, `VK-Cloud-infra` with the **Active** status will appear in the **Cloud Site** block.
   - If the process completes with errors, restart it:

     1. In the **Cloud Sites** block, click the **Delete** button for the process that completed with an error, and confirm the deletion.
     1. In the **Migration plans** block, click the **Edit** button for the `MR-plan` plan.
     1. Make the necessary changes (in basic or expert mode).
     1. Click the **Save** button.
     1. Run the plan again.

## 4. Check the functionality of the added VM {params[number=1.5;position=prefix;anchor=includes-migrate-hstx-check]}

Find the added VM in VK Cloud (`<PROJECT_PID>_cloud_agent`), [perform](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage) arbitrary operations on it.

## Delete unused resources {params[number=1.6;position=prefix;anchor=includes-migrate-hstx-delete]}

Running VMs consume computing resources and are [charged](https://cloud.vk.com/docs/en/computing/iaas/tariffication). If you no longer need them:

- Delete the `Ubuntu-MR` VM added to the Hystax Acura [console](https://migration.mcs-cloud.ru).
- Delete (detach) the `VK-Cloud-infra` backup infrastructure via the Hystax Acura [console](https://migration.mcs-cloud.ru).
- [Delete](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-delete) the Floating IP address, if one was created during migration.
