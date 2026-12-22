# Ошибка CORS при загрузке файлов в бакет веб-приложением {params[number=1;position=prefix;anchor=s3-cors-problem]}

Веб-приложение пытается загрузить файл в бакет VK Object Storage, но запрос блокируется браузером. В консоли разработчика отображается ошибка, связанная с правилами [CORS](../../concepts/access/s3-cors#s3-concepts-cors), например, `Access to XMLHttpRequest at '...' from origin '...' has been blocked by CORS policy`.

Проблема возникает из-за механизма безопасности веб-браузера Same-Origin Policy (SOP). Этот механизм запрещает скрипту на одном источнике (origins) делать запросы к другому источнику, если это не разрешено в явном виде. Для разрешения такого взаимодействия VK Object Storage должен вернуть специальные HTTP-заголовки.

### Решение {params[anchor=s3-cors-problem-resolve]}

Проверьте и исправьте правила [CORS](../../concepts/access/s3-cors#s3-concepts-cors):


1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите ![Меню](../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
1. Перейдите на вкладку **CORS**.
1. [Добавьте или отредактируйте](../../instructions/access-management/cors#s3-instructions-cors) правило CORS:

   - `AllowedOrigins`: укажите домен вашего веб-приложения. Использование символа `*` разрешит доступ с любого домена.
   - `AllowedMethods`: укажите HTTP-метод, который использует ваше веб-приложение для загрузки, например, `PUT` или `POST`.
   - `AllowedHeaders`: укажите разрешенные заголовки запросов от веб-приложения, например, `Content-Type`, `Authorization`, `x-amz-acl`. Использование символа `*` разрешит запросы с любыми заголовками.
