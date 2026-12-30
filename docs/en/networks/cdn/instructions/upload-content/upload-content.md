# Uploading content to CDN {params[number=1;position=prefix;anchor=cdn-upload-content]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Content can be uploaded to the CDN resource cache in advance, before consumers request it, to [reduce the load](../../concepts/about) on origin servers.

To upload content to the CDN:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Navigate](https://msk.cloud.vk.ru/app/) to the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Go to the **CDN** → **CDN resources** section.
1. Upload the content using one of the following methods:

   <tabs>
   <tablist>
   <tab>CDN resource context menu</tab>
   <tab>CDN resource page</tab>
   </tablist>
   <tabpanel>
   
   
      
     1. Click ![ ](../../../../assets/more-icon.svg "inline") for the desired CDN resource and select **Upload to CDN**.
     1. In the window that opens, specify the paths to the files that need to be uploaded to the CDN. The path must not contain information about the origin server: an IP address or a domain name. Each path must be on a new line.
     1. Click the **Fill cache** button.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
     1. Click the CDN resource name and go to the **Content** tab.
     1. In the **Cache preloading** block, specify the values of the **File paths without domain** parameter: paths to the files that need to be uploaded to the CDN. The path must not contain information about the origin server: an IP address or a domain name. Each path must be on a new line.
     1. Click the **Fill cache** button.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>