# Сервисті жүктеу кезеңдері {params[number=1;position=prefix;anchor=ibservice_upload_phases]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Image-based қосымшаны жүктеу кезеңдері ([1] сурет):

1. {linkto(../ibservice_upload_localtest#ibservice_upload_localtest)[text](#pic_upload_phases).
1. [Манифесттерді жүйеорталықтау жүйесімен тесттеу](../ibservice_upload_deploysystemtest#ibservice_upload_deploysystemtest).
1. [Сервистік пакетті дүкенге жүктеу](../ibservice_upload_package#ibservice_upload_package).
1. [Сервистің бейнесін жариялау](../ibservice_upload_publish_image#ibservice_upload_publish_image).
1. [Сервисті жариялау](../ibservice_upload_publish#ibservice_upload_publish).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_upload_phases" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/IB_upload_phases.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 1 — Image-based қосымшаны дүкенге жүктеу кезеңдері</div>
</div>

Terraform манифесттерін тестілеуге дейін бұлттық платформаның бұрыннан бар ресурстарының параметрлерінің (мысалы, ВМ түрі, сервистің бейнесі) манифесттерде дұрыс көрсетілгенін тексеріңіз. [VK CS провайдерінің деректер көздерін](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs/data-sources) пайдаланыңыз. Terraform-ды орнату мен баптау [Terraform манифесін жергілікті тестілеу](../ibservice_upload_localtest#ibservice_upload_localtest) бөлімінде келтірілген.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Бұлттық платформада көрсетілген ВМ түрінің бар екенін тексеру мысалы</div>
<div class="pp-caption-block__content">

```hcl
data "vkcs_compute_flavor" "compute" {
flavor_id = "4e115a9b-XXXX-95cf130d63c7"
}
```

</div>
</div>

<info>



Бұлттық платформаның бұрыннан бар ресурстарының параметрлерін тексеру манифесттерді тестілеу уақытын қысқартады және қате конфигурациясы бар ресурстарды жасау әрекеттерін болдырмайды.

</info>