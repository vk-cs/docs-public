Загрузка сервисного пакета image-based приложения на Marketplace выполняется с помощью системы развертывания через сервис Infra API. В процессе задействованы следующие компоненты платформы VK Cloud:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Infra API</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Является точкой интеграции магазина и платформы VK Cloud для развертывания image-based приложений. Infra API проверяет данные пользователя, загружающего сервисный пакет или развертывающего инстанс сервиса. После успешной проверки Infra API получает доступ к межсервисному взаимодействию для создания ресурсов, описанных в манифесте Terraform. Infra API взаимодействует с системой развертывания и сервисом управления конфигурациями</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Система развертывания (Deployment system)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обеспечивает развертывание image-based приложения на ВМ в VK Cloud. Управляет инфраструктурой и ПО сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Image-based брокер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управляет жизненным циклом инстанса сервиса, включает в себя тенанты. Тенанты объединяют image-based приложения одного поставщика (`vendor`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис управления конфигурациями (Configuration system)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервер, на котором хранится:

* Конфигурация, описанная в манифестах Terraform.
* Результаты выполнения скриптов.
* Текущая конфигурация инстанса сервиса.

Предоставляет доступ к актуальной версии агента, устанавливаемой на ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Агент Marketplace (Agent)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Программное обеспечение, устанавливаемое на ВМ в процессе развертывания сервиса. Подробнее — в разделе [Агент Marketplace](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/ib_image_agent)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервисный пакет (VK Cloud product package)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Структурированный набор YAML-файлов и манифестов Terraform</p></td>
</tr>
</tbody>
</table>

Ниже приведена схема взаимодействия перечисленных компонентов в процессе загрузки image-based приложения.

<img src="../../assets/IB_upload.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

На схеме `NameSpace_test` и `NameSpace_public` — тестовые и открытые пространства имен Marketplace. Для каждого сервиса заданы в сервисном ключе, который поставщик получает от Marketplace при подготовке к загрузке
