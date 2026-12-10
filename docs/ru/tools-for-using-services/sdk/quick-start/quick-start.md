# {heading(Как начать работать с SDK)[id=sdk-quick-start]}

{note:warn}
Продукт находится в стадии бета-тестирования. API и функциональность могут измениться до официального релиза.
{/note}

SDK поддерживает работу с большинством сервисов {var(cloud)} и доступен для [языка Go](https://github.com/vk-cs/sdk-go/blob/main/README.ru.md). Для других языков программирования используйте {linkto(../../api#tools-api)[text=API]} напрямую.

Пройдя все шаги быстрого старта, вы:

1. Установите SDK для Go.
2. Выполните первые операции с ресурсами {var(cloud)}: создадите диск и сеть, просмотрите список доступных типов дисков.

## {heading(Подготовительные шаги)[id=sdk-quick-start-prepare]}

1. {linkto(../../../access/iam/instructions/service-account-manage#service-account-create)[text=Создайте]} сервисную учетную запись и назначьте ей {linkto(../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions)[text=роли]}, необходимые для работы с сервисами {var(cloud)} через SDK.

    Для сценариев ниже достаточно ролей:

    - {linkto(../../../access/iam/concepts/roles-reference#mcs_admin_vm_junior)[text=Младший администратор ВМ]} — для создания диска;
    - {linkto(../../../access/iam/concepts/roles-reference#mcs_admin_network)[text=Администратор сети]} — для создания сети;
    - {linkto(../../../access/iam/concepts/roles-reference#mcs_viewer)[text=Наблюдатель]} — для просмотра списка доступных типов дисков.

1. {linkto(../../../access/iam/instructions/service-account-manage#service-account-authorize)[text=Авторизуйтесь]} в OpenStack CLI с помощью сервисной учетной записи, созданной ранее.

1. {linkto(../../api/rest-api/case-keystone-token#rest-api-keystone-token)[text=Убедитесь]}, что генерация токена проходит без ошибок. При запуске сценариев значение токена будет создано автоматически и записано в переменную окружения.

    Токен доступа — один из способов аутентификации сервисной учетной записи, который использует SDK. Другие способы описаны в [README SDK](https://github.com/vk-cs/sdk-go/blob/main/README.ru.md#аутентификация).

## {heading(1. Установите SDK)[id=sdk-quick-start-prepare-install]}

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

1. [Установите](https://github.com/vk-cs/sdk-go/blob/main/README.ru.md#установка) SDK в созданную директорию целиком или выборочно для конкретного сервиса {var(cloud)}.

## {heading(2. Выполните операции с ресурсами {var(cloud)} с помощью SDK)[id=sdk-quick-start-run]}

Для примера далее используются следующие данные:

[cols="1,1", options="header"]
|===
| Параметр
| Значение

| Базовый URL API
| * Россия: `https://msk.cloud.vk.ru/cloud-api/v1`
* Казахстан: `https://kz.cloud.vk.ru/cloud-api/v1`

| Переменная окружения с токеном доступа
| `YOUR_TOKEN`

| Имя диска (`Name`)
| `ssd-20`

| Размер диска в ГБ (`Size`)
| `20`

| Тип диска (`VolumeType`)
| `ceph-ssd`

| Зона доступности диска (`AvailabilityZone`)
| `MS1`

| Имя сети (`Name`)
| `my-network`

| Описание сети (`Description`)
| `backend network`
|===

При выполнении сценариев ниже замените эти значения на актуальные для вашего проекта.

{cut(Создание диска)}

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
   * `AvailabilityZone` — зона доступности. Подробнее в разделе {linkto(../../../start/concepts/architecture#architecture-az)[text=Зоны доступности]}.

1. Экспортируйте токен доступа в переменную окружения `YOUR_TOKEN` и запустите файл `main.go`:

   ```console
   export YOUR_TOKEN=$(openstack token issue -c id -f value)
   go run main.go
   ```

   В командной строке должен отобразиться статус операции `SUCCESS` с указанием ID диска:

   ```console
   Диск создан: id=<ID_ДИСКА>, статус операции=SUCCESS
   ```

{/cut}

{cut(Создание сети)}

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
{/cut}

{cut(Просмотр списка доступных типов дисков)}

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

{/cut}

## {heading(Удалите неиспользуемые ресурсы)[id=sdk-quick-start-delete]}

Созданные диск и сеть расходуют квоты, при этом диск тарифицируется. Если они были созданы в тестовых целях и больше вам не нужны, удалите их:

1. {linkto(../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-delete)[text=Удалите]} диск `ssd-20`.
1. {linkto(../../../networks/vnet/instructions/net#vnet-net-delete)[text=Удалите]} сеть `my-network`.
