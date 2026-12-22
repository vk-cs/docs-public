# Этапы загрузки сервиса {params[number=1;position=prefix;anchor=ibservice_upload_phases]}

Этапы загрузки image-based приложения ([рисунок 1](#pic_upload_phases)):

1. [Локальное тестирование манифеста Terraform](../ibservice_upload_localtest#ibservice_upload_localtest).
1. [Тестирование манифестов с системой развертывания](../ibservice_upload_deploysystemtest#ibservice_upload_deploysystemtest).
1. [Загрузка сервисного пакета в магазин](../ibservice_upload_package#ibservice_upload_package).
1. [Публикация образа сервиса](../ibservice_upload_publish_image#ibservice_upload_publish_image).
1. [Публикация сервиса](../ibservice_upload_publish#ibservice_upload_publish).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_upload_phases" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/IB_upload_phases.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 1 — Этапы загрузки image-based приложения в магазин</div>
</div>

Перед тестированием манифестов Terraform проверьте, что параметры уже существующих ресурсов облачной платформы (например, тип ВМ, образ сервиса) указаны в манифестах верно. Используйте [источники данных провайдера VK CS](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs/data-sources). Установка и настройка Terraform приведена в разделе [Локальное тестирование манифеста Terraform](../ibservice_upload_localtest#ibservice_upload_localtest).

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример проверки того, что указанный тип ВМ существует в облачной платформе</div>
<div class="pp-caption-block__content">

```hcl
data "vkcs_compute_flavor" "compute" {
flavor_id = "4e115a9b-XXXX-95cf130d63c7"
}
```

</div>
</div>

<info>



Проверка параметров существующих ресурсов облачной платформы сократит время тестирования манифестов и исключит попытки создания ресурсов с некорректной конфигурацией.

</info>
