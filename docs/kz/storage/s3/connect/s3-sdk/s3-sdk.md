# SDK {params[number=1;position=prefix;anchor=s3-connect-sdk]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage қызметіне SDK көмегімен қосылу үшін:

1. Қажетті құралдарды немесе SDK орнатыңыз:

   - [PowerShell-ге арналған құралдар](https://docs.aws.amazon.com/powershell).
   - [Java-ға арналған SDK](https://docs.aws.amazon.com/sdk-for-java/index.html).
   - [.NET-ке арналған SDK](https://docs.aws.amazon.com/sdk-for-net/index.html).
   - [JavaScript-ке арналған SDK](https://docs.aws.amazon.com/sdk-for-javascript/index.html).
   - [Ruby-ге арналған SDK](https://docs.aws.amazon.com/sdk-for-ruby/index.html).
   - [Python-ға арналған SDK (Boto)](http://boto3.amazonaws.com/v1/documentation/api/latest/index.html).
   - [PHP-ге арналған SDK](https://docs.aws.amazon.com/sdk-for-php/index.html).
   - [Go-ға арналған SDK](https://docs.aws.amazon.com/sdk-for-go).
   - [iOS және Android үшін Mobile SDK](https://docs.amplify.aws).

1. Бұрын жасалмаса, [аккаунт](../../instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key) және [бакет](../../instructions/buckets/create-bucket#s3-instructions-create-bucket) жасаңыз. Қосылу деректерін сақтаңыз:


   <tabs>
   <tablist>
   <tab>Мәскеу өңірі</tab>
   <tab>Қазақстан өңірі</tab>
   </tablist>
   <tabpanel>
   
   

   - Endpoint URL: `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru`.
   - Access Key ID: аккаунт жасау кезінде алынған қатынау кілтінің идентификаторы.
   - Secret Key: аккаунт жасау кезінде алынған құпия кілт.
   - Default region name: `ru-msk`.

   
   
   </tabpanel>
   <tabpanel>
   
   

   - Endpoint URL: `https://hb.kz-ast.vkcloud-storage.ru`.
   - Access Key ID: аккаунт жасау кезінде алынған қатынау кілтінің идентификаторы.
   - Secret Key: аккаунт жасау кезінде алынған құпия кілт.
   - Default region name: `kz-ast`.

   
   
   </tabpanel>
   </tabs>

   


1. VK Object Storage қызметіне қосылу параметрлерін келесі тәсілдердің бірімен конфигурациялаңыз:

   - Деректерді `~/.aws/credentials` конфигурациялық файлына қосыңыз.

     Мұндай тәсілді қолдайтын құралдар мен SDK-ның толық тізімі [AWS ресми құжаттамасында](https://docs.aws.amazon.com/sdkref/latest/guide/supported-sdks-tools.html) келтірілген.

   - Деректерді орта айнымалыларында көрсетіңіз:

     <tabs>
     <tablist>
     <tab>Linux (bash) / MacOS (zsh)</tab>
     <tab>Windows (PowerShell)</tab>
     </tablist>
     <tabpanel>
     
     

     ```console
     export AWS_ACCESS_KEY_ID=<КІЛТ_ИДЕНТИФИКАТОРЫ>
     export AWS_SECRET_ACCESS_KEY=<ҚҰПИЯ_КІЛТ>
     export AWS_DEFAULT_REGION=<ӨҢІР>
     ```

     
     
     </tabpanel>
     <tabpanel>
     
     

     ```console
     $Env:AWS_ACCESS_KEY_ID="<КІЛТ_ИДЕНТИФИКАТОРЫ>"
     $Env:AWS_SECRET_ACCESS_KEY="<ҚҰПИЯ_КІЛТ>"
     $Env:AWS_DEFAULT_REGION="<ӨҢІР>"
     ```

     
     
     </tabpanel>
     </tabs>

     <warn>

     
     Кейбір құралдар мен SDK `AWS_DEFAULT_REGION` айнымалысын оқымай, өңірді басқа тәсілмен көрсетуді талап етуі мүмкін — қажетті құралдың құжаттамасын тексеріңіз.
     

     </warn>

   - Деректерді тікелей бастапқы кодқа қосыңыз.

1. Орнатылған SDK арқылы VK Object Storage қызметіне қосылыңыз.

   Төмендегі мысалдарда сәтті қосылған кезде Мәскеу өңірі үшін қойманың бакеттер тізімі шығарылады.

   <details>
   <summary>Python мысалы</summary>


   Объектілік қоймаға қосылу параметрлерінің барлығы бастапқы кодта көрсетілген.

   ```python
   import boto3
   session = boto3.session.Session()
   s3_client = session.client(
       service_name = 's3',
       endpoint_url = 'https://hb.ru-msk.vkcloud-storage.ru',
       aws_access_key_id = '<YOUR_ACCESS_KEY>',
       aws_secret_access_key = '<YOUR_SECRET_KEY>',
       region_name='ru-msk'
   )

   response = s3_client.list_buckets()

   for key in response['Buckets']:
       print(key['Name'])
   ```

   
   </details>

   <details>
   <summary>Go мысалы</summary>


   Аккаунт кілтінің идентификаторы мен құпия кілт сәйкесінше `AWS_ACCESS_KEY_ID` және `AWS_SECRET_ACCESS_KEY` орта айнымалыларына қосылған. Объектілік қоймаға қатынау үшін қалған деректер бастапқы кодта көрсетілген.

   ```go
   package main

   import (
       "github.com/aws/aws-sdk-go/aws"
       "github.com/aws/aws-sdk-go/aws/session"
       "github.com/aws/aws-sdk-go/service/s3"
       "log"
   )

   const (
       vkCloudHotboxEndpoint = "https://hb.ru-msk.vkcloud-storage.ru"
       defaultRegion = "ru-msk"
   )

   func main() {
       sess, _ := session.NewSession()

       c := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

       if res, err := svc.ListBuckets(nil); err != nil {
           log.Fatalf("Unable to list buckets, %v", err)
       } else {
           for _, b := range res.Buckets {
               log.Printf("* %s created on %s \n", aws.StringValue(b.Name), aws.TimeValue(b.CreationDate))
           }
       }
   }
   ```

   
   </details>