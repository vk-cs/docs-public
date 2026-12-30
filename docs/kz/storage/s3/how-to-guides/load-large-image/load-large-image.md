# Үлкен көлемдегі ОС бейнесінен диск жасау {params[number=1;position=prefix;anchor=s3-load-large-image]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud жүйесінде жүктеп алынатын операциялық жүйелердің бейнелерінің өлшеміне [шектеулер қойылған](../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-s3). Лимиттен асқан кезде мына түрдегі хабарлама пайда болады:

```txt
HttpException: 413: Client Error for url: https://infra.mail.ru:9292/v2/images/1f06dce4-XXXX-444c-bcaa-896ed69023c1/file, Request Entity Too Large
```

Төменде VK Cloud объектілік қоймасы арқылы 500 ГБ-тан үлкен өлшемдегі ОС бейнесінен диск жасау қарастырылған.

Пайдаланылатын құралдар:

- өлшемі кемінде 500 ГБ виртуалды машина;
- Linux тобындағы жергілікті машина, онда:

  - [gzip](https://www.gnu.org/software/gzip/manual/gzip.html) утилитасы орнатылған;
  - өлшемі кемінде 500 ГБ `image.raw` ОС бейнесінің файлы бар.

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=s3-load-large-image-prepare]}

1. [Аккаунт](../../instructions/access-management/access-keys#s3-instructions-access-keys) және `uc_bucket` [бакетін](../../instructions/buckets/create-bucket#s3-instructions-create-bucket) жасаңыз.
1. AWS CLI [орнатылғанын және бапталғанын](../../connect/s3-cli#s3-connect-cli) тексеріңіз. Онда бакетке қосылу деректерін (`Access key ID` және `Secret key`) көрсетіңіз. `~/.aws/config` конфигурациялық файлын ашып, оған өзгертулер енгізіңіз:

   ```txt
   [default]
   region = ru-msk
   output = json
   s3 =
       max_concurrent_requests = 20
       max_queue_size = 10000
       multipart_threshold = 1024MB
       multipart_chunksize = 384MB
       addressing_style = path
   ```

1. VK Cloud бұлтында Ubuntu 22.04 ВМ [жасаңыз](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create).
1. ВМ-ға [gzip](https://www.gnu.org/software/gzip/manual/gzip.html) утилитасын орнатыңыз.
1. Өлшемі кемінде 600 ГБ диск [жасап](../../../../computing/iaas/instructions/volumes/volumes-create#iaas-volumes-create), оны ВМ-ға [қосыңыз](../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-mount-disk).

## 1. Бейнені жергілікті машинадан объектілік қоймаға жүктеп салыңыз {params[number=1.2;position=prefix;anchor=s3-load-large-image-download]}

1. Жергілікті машинада команданы орындаңыз:

   ```console
   dd if=./image.raw bs=32M | gzip -c | aws s3 cp - s3://uc_bucket/image.raw.gz --endpoint-url http://hb.ru-msk.vkcloud-storage.ru
   ```

1. Жүктеп салу басталғанын мына команда арқылы тексеріңіз:

   ```console
   aws s3api list-multipart-uploads --bucket uc_bucket --endpoint-url http://hb.ru-msk.vkcloud-storage.ru
   ```

   <details>
   <summary>Команда шығысының мысалы</summary>


   ```json
    {
        "Uploads": [
            {
                "UploadId": "3ceXH7brs7r8DohqQ9BsJzfjkkhMxQux67Z8MQXYGh9BvfrmffLufWMzwiLWPbU3XkWE3ibSefgQ1GU81ER66EEHfKMZM8xxqRsDkBaN63XXXX",
                "Key": "image.raw.gz",
                "Initiated": "2021-12-08T11:57:42.929000+00:00",
                "StorageClass": "STANDARD",
                "Owner": {
                    "DisplayName": "mcs0000000000",
                    "ID": "4ed36441-69f5-4ac7-XXXX-07013f9ac3c5"
                },
                "Initiator": {
                    "ID": "P95mF7Kjo6aEfpiLA7XXXXX",
                    "DisplayName": "mcs0000000000"
                }
            }
        ]
    }
   ```

   
   </details>

1. Партицияларды мына команда арқылы тексеріңіз:

   ```console
   aws s3api list-parts --bucket uc_bucket --endpoint-url http://hb.ru-msk.vkcloud-storage.ru --key image.raw.gz  --upload-id 3ceXH7brs7r8DohqQ9BsJzfjkkhMxQux67Z8MQXYGh9BvfrmffLufWMzwiLWPbU3XkWE3ibSefgQ1GU81ER66EEHfKMZM8xxqRsDkBaN63XXXX
   ```

   <details>
   <summary>Команда шығысының мысалы</summary>


   ```json
    {
        "Parts": [
            {
                "PartNumber": 1,
                "LastModified": "2021-12-08T11:57:49.613000+00:00",
                "ETag": "\"6c8659343a53b1c4247e3769548e7181\"",
                "Size": 402653184
            },
            {
                "PartNumber": 2,
                "LastModified": "2021-12-08T11:57:49.019000+00:00",
                "ETag": "\"dc6138a7be543ec5b720e9a2a6273b76\"",
                "Size": 402653184
            }
        ],
        "Initiator": {
            "ID": "P95mF7Kjo6aEfpiLA7XXXXX",
            "DisplayName": "mcs0000000000"
        },
        "Owner": {
            "DisplayName": "mcs0000000000",
            "ID": "P95mF7Kjo6aEfpiLA7XXXXX"
        },
        "StorageClass": "STANDARD"
    }
   ```

   
   </details>

1. Объектілік қоймаға жүктеп салудың аяқталуын күтіңіз. `aws s3api list-multipart-uploads` командасының шығысында `Uploads` блогінде деректер болмауы тиіс.

## 2. Бейнені VK Cloud дискіне жүктеп салыңыз {params[number=1.3;position=prefix;anchor=s3-load-large-image-download-on-volume]}

1. SSH көмегімен ВМ-ға [қосылыңыз](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix).
1. Қосылған дискінің бар екенін `lsblk` командасы арқылы тексеріңіз.

   <details>
   <summary>Команда шығысының мысалы</summary>


   ```console
   NAME  MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
   vda   252:0   0  10G  0  disk
   -vda1 252:1   0  10G  0  part /
   vdb   252:16  0  600G 0  disk
   ```

   
   </details>

1. Бейнені мына команда арқылы дискіге орналастырыңыз:

   ```console
   wget https://uc_bucket.hb.ru-msk.vkcloud-storage.ru/image.raw.gz -O - | gunzip | dd of=/dev/vdb bs=32M
   ```

1. Оған ОС бейнесі орналастырылған дискіні жүктегіш (bootable) ретінде [белгілеңіз](../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-changing-bootable-attribute).
1. ВМ-ның root-дискин ОС бейнесі орналастырылған дискіге [ауыстырыңыз](../../../../computing/iaas/instructions/vm/vm-root-replace#iaas-vm-root-replace).
1. ВМ [іске қосыңыз](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart). Іске қосудың сәтті өткенін тексеріңіз.

Сондай-ақ, ОС бейнесі орналастырылған дискіні ағымдағы ВМ-нан [ажыратып](../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-mount-disk), оны басқа ВМ үшін [root-диск алмастырушысы](../../../../computing/iaas/instructions/vm/vm-root-replace#iaas-vm-root-replace) ретінде пайдалана аласыз.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.4;position=prefix;anchor=s3-load-large-image-delete]}

Жасалған ресурстар тарифтенеді және есептеу ресурстарын тұтынады. Егер олар сізге қажет болмаса:

- ВМ [жойыңыз](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) немесе [тоқтатыңыз](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart).
- `uc_bucket` бакетін [жойыңыз](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).
- Дискіні [жойыңыз](../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-delete).