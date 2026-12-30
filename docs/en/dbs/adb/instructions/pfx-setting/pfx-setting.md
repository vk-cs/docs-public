# Setting up ADB connections {params[number=1;position=prefix;anchor=adb-pfx-setting]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Adding a PXF connection {params[number=1.1;position=prefix;anchor=adb-pfx-add-pxf]}

A PXF connection allows Arenadata DB to work with external data sources. These can be both third-party DBMSs and data in text and binary formats.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Аналитические БД → Инстансы АБД** section.
1. Click the name of the desired ADB instance.
1. On the **PXF подключения** tab, click the **Добавить PXF подключение** button.
1. In the **Подключение** field, select the desired connection type and set the corresponding parameters:

    <tabs>
    <tablist>
    <tab>S3</tab>
    <tab>Kafka</tab>
    <tab>Hive</tab>
    <tab>Postgres</tab>
    <tab>Clickhouse</tab>
    <tab>HDFS</tab>
    <tab>Oracle</tab>
    <tab>MS SQL</tab>
    <tab>MySQL</tab>
    </tablist>
    <tabpanel>
    
    
        
    - **Название PXF подключения**: enter the PXF connection name.
    - **Бакет S3**: select a VK Object Storage bucket or [create a new bucket](../../../../storage/s3/instructions/buckets/create-bucket).

        The bucket name must comply with the [recommended rules](../../../../storage/s3/concepts/about).

        The bucket name cannot be changed after creation.

    - **Путь внутри бакета**: specify the path inside the bucket in the `/folder1/` format.

        This directory can contain files in text and binary formats [supported by the Greenplum kernel](https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-greenplum-platform-extension-framework/7-0-0/gp-pxf/nfs_pxf.html).

    - **S3 Access Key ID**: specify the access key identifier.
    - **S3 Secret Key**: specify the secret access key.

    
    
    </tabpanel>
    <tabpanel>
    
    
    
    - **Название PXF подключения**: enter the PXF connection name.
    - **Bootstrap Servers**: specify the list of Kafka brokers separated by commas in the `<HOST_NAME>:<PORT>` or `<IP_ADDRESS>:<PORT>` format.
    - **Kafka-Топик**: specify the Kafka topic name.

    
    
    </tabpanel>
    <tabpanel>
    
    
    
    - **Название PXF подключения**: enter the PXF connection name.
    - **Hostname**: enter the name of the Hive host for which the PXF connection will be added.
    - **Порт**: specify the port number for the Hive host. The default value is `10000`.
    - **Наименование базы данных**: enter the name of the database you want to connect as a source.
    - **Логин**: enter the database administrator login.
    - **Пароль**: enter the database administrator password.

    
    
    </tabpanel>
    <tabpanel>
    
    
    
    - **Название PXF подключения**: enter the PXF connection name.
    - **Hostname/IP**: enter the name or IP address of the Postgres host for which the PXF connection will be added.
    - **Порт**: specify the port number for the Postgres host. The default value is `5432`.
    - **Наименование базы данных**: enter the name of the database you want to connect as a source.
    - **Логин**: enter the database administrator login.
    - **Пароль**: enter the database administrator password.
    - **TLS-сертификат**: enter the TLS certificate in the PEM format. Using a TLS certificate helps protect data during transmission and improve connection security.

    
    
    </tabpanel>
    <tabpanel>
    
    
    
    - **Название PXF подключения**: enter the PXF connection name.
    - **Hostname/IP**: enter the name or IP address of the Clickhouse host for which the PXF connection will be added.
    - **Порт**: specify the port number for the Clickhouse host. The default value is `8123`.
    - **Наименование базы данных**: enter the name of the database you want to connect as a source.
    - **Логин**: enter the database administrator login.
    - **Пароль**: enter the database administrator password.
    - **TLS-сертификат**: enter the TLS certificate in the PEM format. Using a TLS certificate helps protect data during transmission and improve connection security.

    
    
    </tabpanel>
    <tabpanel>
    
    
    
    - **Название PXF подключения**: enter the PXF connection name.
    - **Hostname/IP**: enter the name or IP address of the HDFS host for which the PXF connection will be added.
    - **Порт**: specify the port number for the HDFS host. The default value is `8020`.

    
    
    </tabpanel>
    <tabpanel>
    
    
    
    - **Название PXF подключения**: enter the PXF connection name.
    - **Hostname/IP**: enter the name or IP address of the Oracle DB host for which the PXF connection will be added.
    - **Порт**: specify the port number for the Oracle DB host. The default value is `1521`.
    - **Наименование базы данных**: enter the name of the database you want to connect as a source.
    - **Логин**: enter the database administrator login.
    - **Пароль**: enter the database administrator password.
    - **TLS-сертификат**: enter the TLS certificate in the PEM format. Using a TLS certificate helps protect data during transmission and improve connection security.

    
    
    </tabpanel>
    <tabpanel>
    
    
    
    - **Название PXF подключения**: enter the PXF connection name.
    - **Hostname/IP**: enter the name or IP address of the MS SQL host for which the PXF connection will be added.
    - **Порт**: specify the port number for the MS SQL host. The default value is `1433`.
    - **Наименование базы данных**: enter the name of the database you want to connect as a source.
    - **Логин**: enter the database administrator login.
    - **Пароль**: enter the database administrator password.
    - **TLS-сертификат**: enter the TLS certificate in the PEM format. Using a TLS certificate helps protect data during transmission and improve connection security.

    
    
    </tabpanel>
    <tabpanel>
    
    
    
    - **Название PXF подключения**: enter the PXF connection name.
    - **Hostname/IP**: enter the name or IP address of the MySQL host for which the PXF connection will be added.
    - **Порт**: specify the port number for the MySQL host. The default value is `3306`.
    - **Наименование базы данных**: enter the name of the database you want to connect as a source.
    - **Логин**: enter the database administrator login.
    - **Пароль**: enter the database administrator password.
    - **TLS-сертификат**: enter the TLS certificate in the PEM format. Using a TLS certificate helps protect data during transmission and improve connection security.

    
    
    </tabpanel>
    </tabs>

1. Click the **Добавить** button.

</tabpanel>
</tabs>

## Viewing PXF connections {params[number=1.2;position=prefix;anchor=adb-pfx-view-pxf]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Аналитические БД → Инстансы АБД** section.
1. Click the name of the desired ADB instance, and then select the **PXF подключения** tab.

    A list of PXF connections with the specified profile type will be displayed.

1. Click the connection name to view detailed information about its parameter values.

</tabpanel>
</tabs>

## Deleting a PXF connection {params[number=1.3;position=prefix;anchor=adb-pfx-delete-pxf]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Аналитические БД → Инстансы АБД** section.
1. Click the name of the desired ADB instance, and then select the **PXF подключения** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the desired connection and select the **Удалить** option.
1. Confirm the deletion.

</tabpanel>
</tabs>