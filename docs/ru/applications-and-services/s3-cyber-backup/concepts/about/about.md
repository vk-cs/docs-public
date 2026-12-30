# О сервисе {params[number=1;position=prefix;anchor=s3-cyber-backup-about]}

Шлюз S3 позволяет сервису [Кибер Бэкап Облачный](../../../../applications-and-services/marketplace/initial-configuration/cyber-backup-quick-start#marketplace-cyber-backup-quick-start) использовать публичный облачный сервис [VK Object Storage](../../../../storage/s3#s3-main) для хранения резервных копий. Это обеспечивает возможность доступа к резервным копиям через интернет.

При подключении Шлюза S3 для Кибер Бэкап Облачный в инфраструктуре VK Cloud создается кластер для хранения резервных копий, который состоит из следующих элементов:

- Виртуальные машины. При настройке и подключении шлюза будет развернут как минимум один сервер на ВМ. Для достижения отказоустойчивости создается кластер из нескольких ВМ.
- Виртуальные диски.
- Бакет VK Object Storage для хранения резервных копий.
- Сетевой балансировщик нагрузки с внешним IP-адресом для распределения нагрузки между ВМ (для отказоустойчивой конфигурации).

Архитектура сервиса:

<img src="./assets/cyber-s3.png" alt="Архитектура сервиса" class="pp-img--align-left pp-img-noBorder" />

Данные, предназначенные для загрузки в публичное облако, сначала сохраняются локально и только после этого отправляются в место назначения.

<err>


Для хранения промежуточных копий используйте постоянное локальное хранилище. Использование временных дисков может привести к потере данных.

</err>

В локальном кластере хранилища должно быть достаточно логического пространства. Например, при ежедневном резервном копировании места должно хватать для резервных копий не за один, а хотя бы за полтора дня.

Резервные копии представляют собой холодные данные со специфической схемой доступа: к этим данным обращаются редко, но они должны быть немедленно доступны при обращении. Для хранения резервных копий в [VK Object Storage](../../../../storage/s3#s3-main) используются бакеты с классом хранения Hotbox и Icebox.

В таблице указаны минимальные конфигурации ВМ для создания кластера хранения.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Ресурсы</th>
<th class="tableblock halign-left valign-top">Один сервер</th>
<th class="tableblock halign-left valign-top">Три сервера (отказоустойчивая конфигурация)</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">vCPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">RAM (ГБ)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSD (ГБ)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">120</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">360</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Standart-4-8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Standart-4-8</p></td>
</tr>
</tbody>
</table>

Количество серверов для настройки шлюза напрямую влияет на производительность при передаче резервных копий в облако. Для крупных проектов с большим объемом данных и инфраструктурой рекомендуется создавать отказоустойчивый кластер.

Чтобы подключить и настроить Шлюз S3 для Кибер Бэкап Облачный, воспользуйтесь [практическим руководством](../../how-to-guides/s3-gateway#s3-cyber-backup-s3-gateway): в нем будет создан кластер хранения в отказоустойчивой конфигурации из трех узлов, где один из узлов выступает в роли сервера управления. Вы также можете организовать кластер из одного узла, который будет использоваться и для управления, и для хранения. В этом случае пропустите шаги руководства, связанные с созданием подчиненных узлов и настройкой высокой доступности.

Если настроить шлюз не удалось, обратитесь в [техническую поддержку](/ru/contacts). В обращении предоставьте информацию по объему инфраструктуры (ВМ) и данных (ГБ), резервные копии которых необходимо создавать. Заявка на развертывание шлюза рассматривается в течение одной рабочей недели.

Перед развертыванием шлюза убедитесь, что в проекте достаточно [квот](../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits).

В процессе развертывания шлюза в вашем проекте VK Cloud будут созданы необходимые облачные ресурсы, а также настроены учетные записи и тенанты.

После развертывания для управления используется панель сервиса Кибер Бэкап Облачный.
