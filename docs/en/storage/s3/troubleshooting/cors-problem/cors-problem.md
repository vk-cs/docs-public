# CORS error when uploading files to a bucket by a web application {params[number=1;position=prefix;anchor=s3-cors-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

A web application attempts to upload a file to a VK Object Storage bucket, but the request is blocked by the browser. The developer console displays an error related to [CORS](../../concepts/access/s3-cors#s3-concepts-cors) rules, for example, `Access to XMLHttpRequest at '...' from origin '...' has been blocked by CORS policy`.

The problem occurs due to the web browser security mechanism Same-Origin Policy (SOP). This mechanism prevents a script on one origin from making requests to another origin unless it is explicitly allowed. To allow such interaction, VK Object Storage must return special HTTP headers.

### Solution {params[anchor=s3-cors-problem-resolve]}

Check and fix the [CORS](../../concepts/access/s3-cors#s3-concepts-cors) rules:


1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.


1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the target bucket.
1. Go to the **Object Storage** → **Buckets** section.
1. Click ![Menu](../../assets/more-icon.svg "inline") for the target bucket and select **Settings**.
1. Go to the **CORS** tab.
1. [Add or edit](../../instructions/access-management/cors#s3-instructions-cors) the CORS rule:

   - `AllowedOrigins`: specify the domain of your web application. Using the `*` character will allow access from any domain.
   - `AllowedMethods`: specify the HTTP method that your web application uses for uploading, for example, `PUT` or `POST`.
   - `AllowedHeaders`: specify the allowed request headers from the web application, for example, `Content-Type`, `Authorization`, `x-amz-acl`. Using the `*` character will allow requests with any headers.