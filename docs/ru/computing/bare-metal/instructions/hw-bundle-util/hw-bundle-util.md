# Сбор диагностических данных утилитой hw-bundle-util {params[number=1;position=prefix;anchor=bare-metal-instructions-hw-bundle-util]}

Для сбора диагностических данных сервера Bare Metal используется [утилита hw-bundle-util](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util).

1. Установите недостающие пакеты с [вспомогательными утилитами](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-collect), которые использует `hw-bundle-util`:

   <tabs>
   <tablist>
   <tab>Red Hat Enterprise Linux</tab>
   <tab>Ubuntu/Debian</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo dnf install -y dmidecode ethtool bind-utils smartmontools rasdaemon edac-utils
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo apt update && \
   sudo apt install -y dmidecode ethtool dnsutils smartmontools rasdaemon edac-utils
   ```

   
   
   </tabpanel>
   </tabs>

1. Скачайте и распакуйте архив с утилитой, а затем выдайте файлу права на исполнение. Выберите команду под архитектуру вашего сервера:

   <tabs>
   <tablist>
   <tab>amd64</tab>
   <tab>arm64</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl -fLO https://bm-hw-testing-util-art.hb.ru-msk.vkcloud-storage.ru/hw-bundle-util/latest/hw-bundle-util_linux_amd64.tar.gz && \
   tar -xvf ./hw-bundle-util_linux_amd64.tar.gz && \
   chmod +x ./hw-bundle-util
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl -fLO https://bm-hw-testing-util-art.hb.ru-msk.vkcloud-storage.ru/hw-bundle-util/latest/hw-bundle-util_linux_arm64.tar.gz && \
   tar -xvf ./hw-bundle-util_linux_arm64.tar.gz && \
   chmod +x ./hw-bundle-util
   ```

   
   
   </tabpanel>
   </tabs>

1. Запустите `hw-bundle-util` с необходимыми [параметрами](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-launch). При запуске без указания дополнительных параметров рядом с исполняемым файлом `hw-bundle-util` будет создан архив `bmaas-bundle.tar.gz`. Если такой файл уже существует, он будет перезаписан.

   Чтобы получить наиболее полные диагностические данные, рекомендуется запускать `hw-bundle-util` с привилегиями суперпользователя через команду `sudo`:

   ```console
   sudo ./hw-bundle-util
   ```

1. Дождитесь завершения работы `hw-bundle-util`.
1. Проверьте [код возврата](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-exit-codes):

   ```console
   echo $?
   ```

   При успешном сборе всех данных в ответе будет указан код `0`.

1. Проверьте готовый результат. Для этого распакуйте архив с отчетом:

   ```console
   tar -xvf bmaas-bundle.tar.gz
   ```

1. Проверьте необходимые файлы. Подробная информация о содержании отчета — в разделе [Содержание отчета](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-report).