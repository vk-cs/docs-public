# Кілттік жұптарды жасау {params[number=1;position=prefix;anchor=terraform-keypair]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<warn>


[Terraform орнатқаныңызды және конфигурациялағаныңызды](../../../quick-start#terraform-quick-start) тексеріңіз.

</warn>

Кілттік жұпты жасау үшін оның конфигурациясы сипатталатын `keypair.tf` файлын жасаңыз. Төмендегі мысалдан мәтінді қосыңыз және инфрақұрылымыңыз үшін параметрлер мәндерін түзетіңіз. Бұл мысалда `test-keypair` атауы бар кілттік жұпты жасау және `output` операторы арқылы ашық және жабық кілттерді экранға шығару сипатталған.

Параметрлердің толық сипаттамасы — [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Кілттік жұпты жасау {params[number=1.1;position=prefix;anchor=terraform-keypair-create]}

<warn>


Осы ресурс арқылы генерацияланған жабық кілт Terraform күй файлыңызда шифрланбаған түрде сақталады. Бұл ресурсты өндірістік орнатулар үшін пайдалану ұсынылмайды. Оның орнына жабық кілт файлын Terraform-нан тыс жерде жасаңыз және оны Terraform жұмыс істейтін жүйеде қауіпсіз таратыңыз.

</warn>

Кілттік жұпты жасау үшін сізге `vkcs_compute_keypair` ресурсы (resource) қажет болады.

```hcl
resource "vkcs_compute_keypair" "keypair" {
  name = "test-keypair"
}

output "public_key" {
  value = vkcs_compute_keypair.keypair.public_key
}

output "private_key" {
  value = vkcs_compute_keypair.keypair.private_key
  sensitive = true
}
```

Мұнда `name` — кілттік жұптың бірегей атауы (міндетті аргумент). Бұл аргументті өзгерту жаңа кілттік жұптың жасалуына әкеледі.

## Өзгерістерді қолдану {params[number=1.2;position=prefix;anchor=terraform-keypair-apply]}

Мысалды `keypair.tf` файлына қосыңыз және келесі командаларды орындаңыз:

```console
terraform init
```
```console
terraform apply
```