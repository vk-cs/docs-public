# Docker-ге қосылу мүмкін емес {params[number=1;position=prefix;anchor=mk8s-docker-connect-problem]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Docker тізіліміне қосылған кезде `x509: certificate signed by unknown authority` қатесі пайда болады.

Мәселе [Docker тізіліміне қосылу](../../connect/docker-registry#mk8s-docker-registry) үшін пайдаланылатын цифрлық сертификаттың түпнұсқалығын тексеру мүмкін болмаған жағдайда туындайды. Мысалы, әдепкі бойынша қосылу үшін жүйе жасаған өздігінен қол қойылған сертификат пайдаланылады.

<info>



[Кластерді жасау](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кезінде контейнер бейнелерін цифрлық сертификаттың түпнұсқалығын тексермей жүктеп алуға және іске қосуға болатын сенімді Docker тізілімдерінің мекенжайларын қоса аласыз.

</info>

### Шешім {params[anchor=mk8s-docker-connect-problem-solution]}

1. Docker конфигурациясының `daemon.json` файлына Docker тізілімінің endpoint мекенжайы бар `insecure-registries` параметрін қосыңыз.

   Мекенжай `<IP_АДРЕС_РЕЕСТРА_DOCKER>:<ПОРТ_РЕЕСТРА_DOCKER>` форматында беріледі.

   `daemon.json` файлын толтыру мысалы:

   ```json
   {
     ...
     "insecure-registries": [
       "192.0.2.2:5000"
     ],
     ...
   }
   ```

1. Docker Engine жүйесін қайта жүктеңіз.
1. Егер мәселе сақталса, [техникалық қолдау қызметіне](/kz/contacts) хабарласыңыз.
