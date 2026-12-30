# VK Object Storage: create a bucket in object storage and upload data to it {params[number=1;position=prefix;anchor=onboarding-create-bucket]}



<info>


This article was translated with the help of artificial intelligence.

</info>

[VK Object Storage](/en/storage/s3/concepts/about) is an object storage with S3 API support that provides reliable scalable storage and stable delivery speed for any objects regardless of the number of concurrent requests. VK Object Storage can be used for streaming media delivery, website hosting, and storing a wide variety of data.

Start working with the [VK Object Storage](https://cloud.vk.ru/storage/) service in any convenient way:

- Follow the [instructions](#onboarding-create-bucket-create), create a bucket, upload an object to it, and grant access to the uploaded object via a link.
- Watch a short [video](#onboarding-create-bucket-video) in which an account that allows managing a bucket via API is created, a bucket is created and access to it is configured, and the bucket settings are demonstrated.
- Take a [lesson](https://cloud.vk.ru/cloud-native-courses/advanced/cloud-storage-s3/) from the free course. The theoretical part of the lesson covers the general characteristics, components, and functions of VK Object Storage. In the practical part, you will create a bucket and connect it to Wordpress for storing media files.
- Watch [webinars](#onboarding-create-bucket-webinars) about working with VK Object Storage.

<info>


The management console interface may differ from what is shown in the video and the lesson.

</info>

## Create a bucket and place an object in it {params[number=1.1;position=prefix;anchor=onboarding-create-bucket-create]}

After completing all the steps of this instruction, you will:

1. [Create](#create_account) an account for the VK Object Storage service.
1. [Create](#create_bucket) a bucket.
1. [Add](#create_public_object) an object with public ACL settings and grant access to it via a link.
1. [Verify](#access_check) access to the object.



### 1. Create an account for the VK Object Storage service {params[number=1.1.1;position=prefix;anchor=create_account]}

   1. [Go](https://msk.cloud.vk.ru/app) to the VK Cloud management console.
   1. Go to the **Object Storage** → **Accounts** section.
   1. Click **Add account** or **Add**.
   1. Specify the account name.
   1. Click **Create**.
   1. In the window that opens, copy and save the access key ID (**Access Key ID**) and the secret key (**Secret Key**).

      <warn>

      
      After the window is closed, the secret key cannot be restored. If the key is lost, create a new one.
      

      </warn>


### 2. Create a bucket {params[number=1.1.2;position=prefix;anchor=create_bucket]}

1. Go to the **Object Storage** → **Buckets** section.
1. Click **Create**.
1. Enter a bucket name that complies with the [recommended rules](../../../../storage/s3/concepts/about#s3-concepts-about-bucket-naming).

   Once the bucket is created, its name cannot be changed.
1. Select the [storage class](../../../../storage/s3/concepts/about#s3-concepts-about-storage-class). You can [change it](../../../../storage/s3/instructions/change-storage-class#s3-instructions-change-storage-class-bucket) later.
1. Click **Create bucket**.


### 3. Add an object with public ACL settings and grant access to it {params[number=1.1.3;position=prefix;anchor=create_public_object]}

1. Add an object:

   1. Click the name of the created bucket.
   1. Click **Add file**.
   1. Select the `Public-read` ACL setting.
   1. Click **Select files** and select any file to upload to the bucket.

1. Grant access to the uploaded object via a direct URL:

   1. Click ![ ](../../../../assets/more-icon.svg "inline") for the previously uploaded object and select **File access**.
   1. Save the generated direct URL.

      The URL looks as follows:

      ```https
      https://<BUCKET_NAME>.hb.ru-msk.vkcloud-storage.ru/...
      ```

### 4. Check access to the object {params[number=1.1.4;position=prefix;anchor=access_check]}
Go to the generated direct URL in your browser. The object [added earlier with public ACL settings](#create_public_object) should load.

### Delete unused resources {params[number=1.1.5;position=prefix;anchor=delete_unused]}

The bucket and the objects uploaded to it are [billed](../../../../storage/s3/tariffication#s3-tariffication). If you no longer need them:

1. [Delete the objects](../../../../storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete).
1. [Delete the bucket](../../../../storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).


## Video instruction {params[number=1.2;position=prefix;anchor=video_bucket]}

This video shows how an account that allows managing a bucket via API is created, a bucket is created and access to it is configured, and the bucket settings in the VK Cloud management console are demonstrated.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="onboarding-create-bucket-video" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239414&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>

## Training course {params[number=1.3;position=prefix;anchor=onboarding-create-bucket-courses]}

Take a [lesson](https://cloud.vk.ru/cloud-native-courses/advanced/cloud-storage-s3/) from the free course.

The theoretical part of the lesson covers the general characteristics, components, and functions of VK Object Storage. In the practical part, you will create a bucket and connect it to Wordpress for storing media files.

## Webinars {params[number=1.4;position=prefix;anchor=onboarding-create-bucket-webinars]}

### How to start working with object storage {params[number=1.4.1;position=prefix;anchor=onboarding-create-bucket-begin]}

You will learn how to create buckets, manage access, protect information using built-in security mechanisms, and integrate VK Object Storage with other cloud products.

<details>
<summary>Webinar recording</summary>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_bucket_begin" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239395&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

### How to build an efficient and resilient object storage {params[number=1.4.2;position=prefix;anchor=onboarding-create-bucket-effective]}

The webinar will help you understand the technical features, architecture, data protection, and integration of VK Object Storage with other services.

<details>
<summary>Webinar recording</summary>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_bucket_effective" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239686&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

### How to use object storage for storing 1C data {params[number=1.4.3;position=prefix;anchor=onboarding-create-bucket-1c]}

The webinar covers the technical details of integrating VK Object Storage with 1C. Topics such as reliability, data protection, and reducing infrastructure costs are discussed.

<details>
<summary>Webinar recording</summary>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_bucket_1c" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239701&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>