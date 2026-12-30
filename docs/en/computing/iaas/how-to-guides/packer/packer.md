Packer allows you to create virtual machine images with the necessary parameters using a configuration file. The Alt Linux 10 OS image in QCOW format will be used as an example.

## Preparatory steps {params[anchor=iaas-packer-preparatory-steps]}

1. [Install](https://developer.hashicorp.com/packer/tutorials/docker-get-started/get-started-install-cli) the latest version of Packer.

   <info>

   

   You can download Packer from the VK Cloud [mirror](https://hashicorp-releases.mcs.mail.ru/packer/).

   

   </info>

1. Make sure that OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and [authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.
1. [Load the image](http://ftp.altlinux.org/pub/distributions/ALTLinux/p10/images/cloud/x86_64/) OS Alt Linux 10 to your computer (file `alt-p10-cloud-x86_64.qcow2`).

## 1. Convert image to RAW format {params[anchor=iaas-packer-convert-image]}

Use the utility `qemu-img`:

1. Install 'qemu-img' if not done before:

    <tabs>
    <tablist>
    <tab>RHEL/Centos</tab>
    <tab>Ubuntu</tab>
    </tablist>
    <tabpanel>
    
    

    ```console
    sudo yum install qemu-img
    ```

    
    
    </tabpanel>
    <tabpanel>
    
    

    ```console
    sudo apt install qemu-utils
    ```

    
    
    </tabpanel>
    </tabs>

1. Run the file conversion using the command:

    ```console
    qemu-img convert -f qcow2 -O raw alt-p10-cloud-x86_64.qcow2 alt-p10-cloud-x86_64.raw
    ```

    The syntax of the conversion command is given in the [official QEMU documentation](https://www.qemu.org/docs/master/tools/qemu-img.html).

## 2. Upload the base image to the cloud {params[anchor=iaas-packer-download-base-image]}

Import the image according to the [instructions](../../instructions/images/images-manage#iaas-images-manage-import).

## 3. Create a Packer configuration file {params[anchor=iaas-packer-create-config-file]}

1. Run the command to search for networks and copy the ID of the required external network:

    ```console
    openstack network list
    ```

1. Run the command to search for images and copy the ID of the required image:

    ```console
    openstack image list
    ```

1. Specify the copied IDs in the following variables:

    ```console
    export NETWORK_ID=<NETWORK_ID>
    export SOURCE_IMAGE=<IMAGE_ID>
    ```

   Here:
   * `<NETWORK_ID>` — ID of the external network that you got in the previous step.
   * `<IMAGE_ID>` —ID of the image that you got in the previous step.

1. Select a configuration template for the new image of the VM, for example, `STD3-2-6`.

   <info>

   

   You can see all the available configuration templates in the **Type of virtual machine** list when [creating a VM](https://msk.cloud.vk.com/app/en/services/infra/servers/add) in the VK Cloud management console.

   

   </info>

1. Create the `altlinux.pkr.hcl` file. In the `flavor` attribute, specify the configuration template you selected in the previous step. In this example, it is `STD3-2-6`.

    <details>
    <summary>altlinux.pkr.hcl</summary>


      ```hcl
      variable "network_id" {
        type = string
        default = "${env("NETWORK_ID")}"
        validation {
          condition     = length(var.network_id) > 0
          error_message = <<EOF
      The NETWORK_ID environment variable must be set.
      EOF
        }
      }

      variable "source_image" {
        type = string
        default = "${env("SOURCE_IMAGE")}"
        validation {
          condition     = length(var.source_image) > 0
          error_message = <<EOF
      The SOURCE_IMAGE environment variable must be set.
      EOF
        }
      }

      source "openstack" "altlinux" {
        flavor       = "STD3-2-6"
        image_name   = "Alt-Linux-P10"
        source_image = "${var.source_image}"
        config_drive            = "true"
        networks = ["${var.network_id}"]
        security_groups = ["default-sprut", "ssh"]
        ssh_username = "altlinux"
        use_blockstorage_volume = "true"
        volume_availability_zone = "MS1"
      }

      build {
        sources = ["source.openstack.altlinux"]
        provisioner "shell" {
          execute_command = "sudo {{ .Path }}"
          inline = [
            "apt-get update",
            "apt-get install -y irqbalance bash-completion bind-utils qemu-guest-agent cloud-utils-growpart",
            "systemctl enable qemu-guest-agent"
            ]
        }
      }
      ```

      <info>

      

      When creating a VM, specify the availability zone in which the disk must be created. Detailed information about the syntax of the configuration file in the [official Packer documentation](https://developer.hashicorp.com/packer/docs/templates/hcl_templates).

      

      </info>

    
    </details>

1. Check the created configuration using the command:

    ```console
    packer validate altlinux.pkr.hcl
    ```

## 4. Upload the prepared image to the cloud {params[anchor=iaas-packer-download-prepare-image]}

1. Run the image creation using the command:

    ```console
    packer build altlinux.pkr.hcl
    ```

1. Wait for the successful download message to appear:

    ```console
    ==> Builds finished. The artifacts of successful builds are:
    --> openstack.altlinux: An image was created: c6320138-035f-40d8-XXXX-e814edb2ce5f
    ```

1. Write down the ID `c6320138-035f-40d8-XXXX-e814edb2ce5f` — you will need it in the next step.

## 5. Complete the image setup {params[anchor=iaas-packer-settings-end]}

1. Set [meta tags](../../instructions/images/image-metadata) to the created image using the command:

    ```console
    openstack image set \
    --property hw_video_model='qxl' \
    --property hw_watchdog_action='reset' \
    --property hw_qemu_guest_agent='yes' \
    --property os_require_quiesce='yes' \
    --property mcs_name='Alt Linux 10' \
    --property mcs_os_distro='debian' \
    --property mcs_os_type='linux' \
    --property mcs_os_version='P10' \
    --property os_admin_user='altlinux' \
    --property os_distro='altlinux-p10' \
    --property os_type='linux' \
    --property os_version='p10' \
    c6320138-035f-40d8-XXXX-e814edb2ce5f
    ```

1. Make sure that the image is displayed correctly.

    <tabs>
    <tablist>
    <tab>Management console</tab>
    <tab>OpenStack CLI</tab>
    </tablist>
    <tabpanel>
    
    

    1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
    1. Go to **Cloud Servers → Images**.
    1. Find the image in the list and click on it. The image page opens.

      The image will also become available when creating a VM.

    
    
    </tabpanel>
    <tabpanel>
    
    

    ```console
    openstack image show c6320138-035f-40d8-XXXX-e814edb2ce5f
    ```

    The result of the command execution:

    ```console
    +------------------+------------------------------------------------------+
    | Field            | Value                                                |
    +------------------+------------------------------------------------------+
    | checksum         | 896ea37e28d82a548cedf1e0aa92XXXX                     |
    | container_format | bare                                                 |
    | created_at       | 2023-03-29T14:06:44Z                                 |
    | disk_format      | raw                                                  |
    | file             | /v2/images/c6320138-035f-40d8-XXXX-e814edb2ce5f/file |
    | id               | c6320138-035f-40d8-XXXX-e814edb2ce5f                 |
    | min_disk         | 0                                                    |
    | min_ram          | 0                                                    |
    | name             | Alt-Linux-P10                             |
    | owner            | b5b7ffd4ef0547e5b222f44555dfXXXX                     |
    | properties       | base_image_ref='1a8aa332-d8ef-4c40-XXXX-cade8b59aea3', boot_roles='mcs_owner', direct_url='s3://user:key@h-int.icebox.q/images-b5b7ffd4ef0547e5b222f44555dfXXXX/c6320138-035f-40d8-XXXX-e814edb2ce5f', hw_qemu_guest_agent='True', hw_video_model='qxl', hw_watchdog_action='reset', image_location='snapshot', image_state='available', image_type='image', instance_uuid='f19e1e54-bce9-4c25-XXXX-e0f40e2cff14', is_ephemeral_root='True', locations='[{'url': 's3://user:key@h-int.icebox.q/images-b5b7ffd4ef0547e5b222f44555dfXXXX/c6320138-035f-40d8-XXXX-e814edb2ce5f', 'metadata': {}}]', mcs_name='Alt Linux 10', mcs_os_distro='debian', mcs_os_type='linux', mcs_os_version='P10', os_admin_user='altlinux', os_distro='altlinux-p10', os_require_quiesce='True', os_type='linux', os_version='p10', owner_project_name='mcsXXXX', owner_specified.openstack.md5='XXXX', owner_specified.openstack.object='images/alt-p10-cloud-x86_64', owner_specified.openstack.sha256='XXXX', owner_user_name='test@vk.team', self='/v2/images/c6320138-035f-40d8-XXXX-e814edb2ce5f', store='s3', user_id='5f48556ef89444dbab8fa82669dXXXX' |
    | protected        | False                                                |
    | schema           | /v2/schemas/image                                    |
    | size             | 1653604352                                           |
    | status           | active                                               |
    | tags             |                                                      |
    | updated_at       | 2023-03-29T14:08:15Z                                 |
    | visibility       | private                                              |
    +------------------+------------------------------------------------------+
    ```

    
    
    </tabpanel>
    </tabs>

## Delete unused resources {params[anchor=iaas-packer-image-delete]}

If you no longer need the image, [delete it](../../instructions/images/images-manage#iaas-images-manage-import).
