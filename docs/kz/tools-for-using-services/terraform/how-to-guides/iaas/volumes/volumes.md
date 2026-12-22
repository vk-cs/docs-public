# Дисктер мен олардың суреттерін басқару {params[number=1;position=prefix;anchor=terraform-volumes]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<warn>


Terraform-ды [орнатып, конфигурациялағаныңызға](../../../quick-start#terraform-quick-start) көз жеткізіңіз.

</warn>

Параметрлердің толық сипаттамасы — [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Диск томын жасау {params[number=1.1;position=prefix;anchor=terraform-volumes-create]}

Том жасау үшін жасалатын томның конфигурациясы сипатталатын `volume.tf` файлын жасаңыз. Төмендегі мысалдағы мәтінді қосыңыз және сіздің томыңызға арналған баптаулар мәндерін түзетіңіз. Осы мысалда `ME1` қолжетімділік аймағында `ceph-ssd` түріндегі көлемі 1 ГБ диск томын жасау сипатталады.

Диск томын жасау үшін блоктық жад томын ұсынатын `vkcs_blockstorage_volume` ресурсы қажет болады. Блоктық жад томдарын жасауға, өзгертуге және жоюға болады.

```hcl
resource "vkcs_blockstorage_volume" "volume" {
  name = "volume"
  description = "test volume"
  metadata = {
    foo = "bar"
  }
  size = 1
  availability_zone = "ME1"
  volume_type = "ceph-ssd"
}
```

Мұнда:

- `name`: томның атауы.
- `description`: томның сипаттамасы.
- `metadata`: том метадеректері үшін кілттер мәндерінің картасы.
- `size`: (міндетті) томның гигабайтпен өлшенген өлшемі.
- `availability_zone`: (міндетті) том сақталатын ДК-нің қолжетімділік аймағының атауы.
- `volume_type`: (міндетті) томның түрі.

### Өзгерістерді қолдану {params[number=1.1.1;position=prefix;anchor=terraform-volumes-apply]}

Мысал мәтінін `volume.tf` файлына қосыңыз және келесі командаларды орындаңыз:

```console
terraform init
```
```console
terraform apply
```

## Күй суретін (snapshot) жасау {params[number=1.2;position=prefix;anchor=terraform-volumes-snapshot-create]}

Диск томының күй суретін жасау үшін жасалатын суреттің конфигурациясы сипатталатын `snapshot.tf` файлын жасаңыз. Төмендегі мысалдағы мәтінді қосыңыз және сіздің инфрақұрылымыңызға арналған баптаулар мәндерін түзетіңіз. Осы мысалда `vkcs_blockstorage_volume.volume.id` ресурсының ID-сы бар диск томының күй суретін жасау сипатталады.

Күй суретін жасау үшін блоктық жадтың күй суретін ұсынатын `vkcs_blockstorage_snapshot` ресурсы қажет болады. Блоктық жад томдарының күй суреттерін жасауға, өзгертуге және жоюға болады.

```hcl
resource "vkcs_blockstorage_snapshot" "snapshot" {
  volume_id = "${vkcs_blockstorage_volume.volume.id}"
  name = "snapshot"
  description = "test snapshot"
  metadata = {
    foo = "bar"
  }
}
```

Мұнда:

- `volume_id`: (міндетті) күй суреті жасалатын томның ID-сы.
- `name`: күй суретінің атауы.
- `description`: күй суретінің сипаттамасы.
- `metadata`: том метадеректері үшін кілттер мәндерінің картасы.

### Өзгерістерді қолдану {params[number=1.2.1;position=prefix;anchor=terraform-volumes-snapshot-apply]}

Мысал мәтінін `snapshot.tf` файлына қосыңыз және келесі командаларды орындаңыз:

```console
terraform init
```
```console
terraform apply
```