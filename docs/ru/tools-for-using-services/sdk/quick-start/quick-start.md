# Как начать работать с SDK {params[number=1;position=prefix;anchor=sdk-quick-start]}

<warn>


Продукт находится в стадии бета-тестирования. API и функциональность могут измениться до официального релиза.

</warn>

SDK поддерживает работу с большинством сервисов VK Cloud и доступен для [языка Go](https://github.com/vk-cs/sdk-go/blob/main/README.ru.md). Для других языков программирования используйте [API](../../api#tools-api) напрямую.

Пройдя все шаги быстрого старта, вы:

1. Установите SDK для Go.
2. Выполните первые операции с ресурсами VK Cloud: создадите диск и сеть, просмотрите список доступных типов дисков.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=sdk-quick-start-prepare]}

1. [Создайте](../../../access/iam/instructions/service-account-manage#service-account-create) сервисную учетную запись и назначьте ей [роли](../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions), необходимые для работы с сервисами VK Cloud через SDK.

    Для сценариев ниже достаточно ролей:

    - [Младший администратор ВМ](../../../access/iam/concepts/roles-reference#mcs_admin_vm_junior) — для создания диска;
    - [Администратор сети](../../../access/iam/concepts/roles-reference#mcs_admin_network) — для создания сети;
    - [Наблюдатель](../../../access/iam/concepts/roles-reference#mcs_viewer) — для просмотра списка доступных типов дисков.

1. [Авторизуйтесь](../../../access/iam/instructions/service-account-manage#service-account-authorize) в OpenStack CLI с помощью сервисной учетной записи, созданной ранее.

1. [Убедитесь](../../api/rest-api/case-keystone-token#rest-api-keystone-token), что генерация токена проходит без ошибок. При запуске сценариев значение токена будет создано автоматически и записано в переменную окружения.

    Токен доступа — один из способов аутентификации сервисной учетной записи, который использует SDK. Другие способы описаны в [README SDK](https://github.com/vk-cs/sdk-go/blob/main/README.ru.md#аутентификация).

## 1. Установите SDK {params[number=1.2;position=prefix;anchor=sdk-quick-start-prepare-install]}

1. Убедитесь, что используете [поддерживаемую версию Go](https://github.com/vk-cs/sdk-go/blob/main/README.ru.md#поддерживаемые-версии-go):

   ```console
   go version
   ```

1. Создайте директорию для проекта:

   ```console
   mkdir <ИМЯ_ПАПКИ>
   ```

   Здесь `<ИМЯ_ПАПКИ>` — имя новой директории. Далее для примера используется `my-app`.

1. Перейдите в созданную директорию и инициализируйте новый модуль Go:

   ```console
   cd my-app
   go mod init my-app
   ```

1. [Установите](https://github.com/vk-cs/sdk-go/blob/main/README.ru.md#установка) SDK в созданную директорию целиком или выборочно для конкретного сервиса VK Cloud.

## 2. Выполните операции с ресурсами VK Cloud с помощью SDK {params[number=1.3;position=prefix;anchor=sdk-quick-start-run]}

Для примера далее используются следующие данные:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Базовый URL API</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> * Россия: `https://msk.cloud.vk.ru/cloud-api/v1`
* Казахстан: `https://kz.cloud.vk.ru/cloud-api/v1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Переменная окружения с токеном доступа</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `YOUR_TOKEN`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Имя диска (`Name`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ssd-20`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Размер диска в ГБ (`Size`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `20`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тип диска (`VolumeType`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Зона доступности диска (`AvailabilityZone`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `MS1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Имя сети (`Name`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `my-network`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Описание сети (`Description`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `backend network`</p></td>
</tr>
</tbody>
</table>

При выполнении сценариев ниже замените эти значения на актуальные для вашего проекта.

<details>
<summary>Создание диска</summary>


1. Создайте файл `main.go` с описанием конфигурации нового диска:

   ```go
   package main

   import (
       "context"
       "fmt"
       "log"
       "os"
       "time"

       "github.com/vk-cs/sdk-go/base/client"
       "github.com/vk-cs/sdk-go/base/client/options"
       "github.com/vk-cs/sdk-go/cloudapi"
       "github.com/vk-cs/sdk-go/services/cinder"
   )

   func main() {
       c := client.NewClient(&options.Options{
            Endpoint:  new("https://msk.cloud.vk.ru/cloud-api/v1"), // Optional
            Auth:      &options.Authentication{Token: new(os.Getenv("YOUR_TOKEN"))},
            Timeout:   new(30 * time.Second),
       })
       api := cloudapi.New(c)

       ctx, cancel := context.WithTimeout(context.Background(), 10*time.Minute)
       defer cancel()

       op, err := api.Cinder.Volume.CreateAndWait(ctx, cinder.VolumeCreate{
           Name:             new("ssd-20"),
           Size:             new(20),
           VolumeType:       new("ceph-ssd"),
           AvailabilityZone: new("MS1"),
       }, nil)
       if err != nil {
           log.Fatalf("create volume: %v", err)
       }
       fmt.Printf("Диск создан: id=%s, статус операции=%s\n", op.ResourceID, op.Status)
   }
   ```

   Здесь:

   * `Name` — имя диска.
   * `Size` — размер диска в ГБ.
   * `VolumeType` — тип диска. Подробнее о том, как получить список доступных типов дисков, в сценарии **Просмотр списка доступных типов дисков**.
   * `AvailabilityZone` — зона доступности. Подробнее в разделе [Зоны доступности](../../../start/concepts/architecture#architecture-az).

1. Экспортируйте токен доступа в переменную окружения `YOUR_TOKEN` и запустите файл `main.go`:

   ```console
   export YOUR_TOKEN=$(openstack token issue -c id -f value)
   go run main.go
   ```

   В командной строке должен отобразиться статус операции `SUCCESS` с указанием ID диска:

   ```console
   Диск создан: id=<ID_ДИСКА>, статус операции=SUCCESS
   ```
</details>

<details>
<summary>Создание сети</summary>


1. Создайте файл `main.go` с описанием конфигурации новой сети:

   ```go
   package main

   import (
       "context"
       "fmt"
       "log"
       "os"
       "time"

       "github.com/vk-cs/sdk-go/base/client"
       "github.com/vk-cs/sdk-go/base/client/options"
       "github.com/vk-cs/sdk-go/cloudapi"
       "github.com/vk-cs/sdk-go/services/sprut"
   )

   func main() {
       c := client.NewClient(&options.Options{
            Endpoint:  new("https://msk.cloud.vk.ru/cloud-api/v1"), // Optional
            Auth:      &options.Authentication{Token: new(os.Getenv("YOUR_TOKEN"))},
            Timeout:   new(30 * time.Second),
       })
       api := cloudapi.New(c)

       ctx, cancel := context.WithTimeout(context.Background(), 10*time.Minute)
       defer cancel()

       op, err := api.Sprut.Network.CreateAndWait(ctx, sprut.NetworkCreate{
           Name:        new("my-network"),
           Description: new("backend network"),
       }, nil)
       if err != nil {
           log.Fatalf("create network: %v", err)
       }

       fmt.Printf("network %s: %s\n", op.ResourceID, op.Status)
   }
   ```

   Здесь `Name` и `Description` — имя и описание сети, которую вы хотите создать.

1. Экспортируйте токен доступа в переменную окружения `YOUR_TOKEN` и запустите файл `main.go`:

   ```console
   export YOUR_TOKEN=$(openstack token issue -c id -f value)
   go run main.go
   ```

   В командной строке должен отобразиться статус операции `SUCCESS` с указанием ID созданной сети:

   ```console
   network <ID_СЕТИ>: SUCCESS
   ```
</details>

<details>
<summary>Просмотр списка доступных типов дисков</summary>


1. Создайте файл `main.go` с запросом на отображение списка доступных типов дисков:

   ```go
   package main

   import (
       "context"
       "fmt"
       "log"
       "os"
       "time"

       "github.com/vk-cs/sdk-go/base/client"
       "github.com/vk-cs/sdk-go/base/client/options"
       "github.com/vk-cs/sdk-go/cloudapi"
   )

   func main() {
       c := client.NewClient(&options.Options{
            Endpoint:  new("https://msk.cloud.vk.ru/cloud-api/v1"), // Optional
            Auth:      &options.Authentication{Token: new(os.Getenv("YOUR_TOKEN"))},
            Timeout:   new(30 * time.Second),
       })
       api := cloudapi.New(c)

       ctx, cancel := context.WithTimeout(context.Background(), 10*time.Minute)
       defer cancel()

       volumeTypes, err := api.Cinder.VolumeType.ListAll(ctx, nil, nil)
       if err != nil {
           log.Fatalf("list volume types: %v", err)
       }
       fmt.Println("Доступные типы дисков:")
       for _, volumeType := range volumeTypes {
           if volumeType != nil && volumeType.Name != nil {
               fmt.Println(*volumeType.Name)
           }
       }
   }
   ```

1. Экспортируйте токен доступа в переменную окружения `YOUR_TOKEN` и запустите файл `main.go`:

   ```console
   export YOUR_TOKEN=$(openstack token issue -c id -f value)
   go run main.go
   ```

   В командной строке должен отобразиться перечень доступных типов дисков:

   ```console
   Доступные типы дисков:
   <ИМЯ_ТИПА_ДИСКА>
   ```
</details>

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=sdk-quick-start-delete]}

Созданные диск и сеть расходуют квоты, при этом диск тарифицируется. Если они были созданы в тестовых целях и больше вам не нужны, удалите их:

1. [Удалите](../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-delete) диск `ssd-20`.
1. [Удалите](../../../networks/vnet/instructions/net#vnet-net-delete) сеть `my-network`.
