# Кесте бойынша резервтік көшіру {params[number=1;position=prefix;anchor=k8s-backup-schedule]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Velero](https://velero.io/docs/main/) құралын кластерлердің резервтік көшірмесін [cron](https://crontab.guru/every-1-minute) форматындағы берілген кесте бойынша баптау және кластерді осы кесте негізінде қалпына келтіру үшін пайдаланыңыз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-backup-schedule-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.
1. [Көз жеткізіңіз](../../../connect/kubectl#k8s-kubectl), `kubectl` көмегімен кластерге қосыла алатыныңызға.
1. [Орнатып, баптаңыз](../../../install-tools/velero#k8s-velero) Velero, егер бұл әлі жасалмаса.

## 1. Резервтік көшіру кестесін жасаңыз {params[number=1.2;position=prefix;anchor=k8s-backup-schedule-create-schedule]}

Қажетті аттар кеңістігі үшін резервтік көшіру кестесін жасаңыз:

```bash
velero schedule create <НАЗВАНИЕ_РАСПИСАНИЯ> --schedule="0 7 * * *" --include-namespaces <ПРОСТРАНСТВО_ИМЕН>
```

Мұнда:

- `<НАЗВАНИЕ_РАСПИСАНИЯ>` — кейіннен оны резервтік көшіру кестелерінің тізімінен таба алатын кестенің атауы.
- `<ПРОСТРАНСТВО_ИМЕН>` — кестені баптау қажет кластердің аттар кеңістігі. Үтір арқылы бірнеше аттар кеңістігін көрсете аласыз. Осындай тізімдеудің мысалы:

   ```console
   --include-namespaces test_namespace1,test_namespace2,test_namespace3
   ```

   Сондай-ақ, кестені баптау кезінде көрсетілген аттар кеңістігіне сәйкес келсе де, резервтік көшіруден жекелеген ресурстарды алып тастай аласыз. Осындай алып тастаудың мысалдары: 

   ```console
   --exclude-resources secrets
   --exclude-namespaces test_namespace1,test_namespace2,test_namespace3
   ```

   Толығырақ [Velero ресми құжаттамасында](https://velero.io/docs/main/resource-filtering/).
- `--schedule` — резервтік көшірмелерді жасау уақытын [cron](https://crontab.guru/every-1-minute) форматында, мысалы `0 7 * * *`, беретін параметр. Әрбір таңба уақыттың нақты бір мәніне сәйкес келеді.

   <details>
   <summary>Резервтік көшірмелерді жасау уақытын қалай көрсету керек</summary>
  

   ```txt
   ┌───────────── минуты (0 - 59)
   │ ┌───────────── часы (0 - 23)
   │ │ ┌───────────── день месяца (1 - 31)
   │ │ │ ┌───────────── месяц (1 - 12)
   │ │ │ │ ┌───────────── день недели (0 - 6) — от воскресенья до субботы; 7 — тоже воскресенье в некоторых системах
   │ │ │ │ │                                   
   │ │ │ │ │
   │ │ │ │ │
   * * * * *
   ```
   
   </details> 

Осындай кесте жұмыс істегенде резервтік көшірмелер күн сайын 07:00-де жасалады. Әр резервтік көшірменің атауы `<НАЗВАНИЕ_РАСПИСАНИЯ>-<TIMESTAMP>` форматында болады, мұндағы `<TIMESTAMP>` — оның жасалған уақыты. Атау мысалы: `daily-backup-20260318070000`.

<warn>


Әдепкі бойынша резервтік көшірменің өмір сүру уақыты — 720 сағат. Осы уақыт өткеннен кейін резервтік көшірме жойылады.

</warn>

## 2. Жасалған кестені қараңыз {params[number=1.3;position=prefix;anchor=k8s-backup-schedule-view-schedule]}

1. Жасалған кестенің таңдалған аттар кеңістігі үшін қолжетімді резервтік көшіру кестелерінің тізімінде пайда болғанына көз жеткізіңіз:

   ```bash
   velero schedule get --namespace <ПРОСТРАНСТВО_ИМЕН> <НАЗВАНИЕ_РАСПИСАНИЯ>
   ```

   Мұнда:

   * `<ПРОСТРАНСТВО_ИМЕН>` — резервтік көшіру кестесі жасалған аттар кеңістігі.
   * `<НАЗВАНИЕ_РАСПИСАНИЯ>` — кестенің атауы.

   Команда шығысының мысалы:

   ```bash
   NAME                      STATUS   CREATED                         SCHEDULE    BACKUP TTL   LAST BACKUP   SELECTOR   PAUSED
   my-schedule               New      2024-11-11 15:35:32 +0600 +06   0 7 * * *   0s           n/a           <none>     false
   ```

2. Келесі команда арқылы кесте параметрлерін тексеріңіз:

   ```bash
   velero schedule describe <НАЗВАНИЕ_РАСПИСАНИЯ>
   ```

   Команда шығысының мысалы:

   ```bash
   Name:         my_schedule
   Namespace:    test_namespace
   Labels:       <none>
   Annotations:  <none>

   Phase:  New

   Paused:  false
   ```

## 3. Деректерді қалпына келтіруді орындаңыз {params[number=1.4;position=prefix;anchor=k8s-backup-schedule-perform-backup]}

Көрсетілген кесте бойынша жасалған резервтік көшірмеден қалпына келтіруді орындаңыз.

```bash
velero restore create --namespace <ПРОСТРАНСТВО_ИМЕН> --from-schedule <НАЗВАНИЕ_РАСПИСАНИЯ>
```

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.5;position=prefix;anchor=k8s-backup-schedule-delete]}

Жұмыс істеп тұрған кластер тарифтеледі және есептеу ресурстарын тұтынады. Егер Velero құралы мен оның көмегімен резервтік көшіруді тексеру үшін жасалған Kubernetes ресурстары енді қажет болмаса, оларды жойыңыз:

1. `restore` ресурсын жойыңыз:

   ```bash
   kubectl -n velero delete restore
   velero restore delete
   ```

1. Velero-ны жойыңыз:

   ```bash
   velero uninstall
   ```

1. [Жойыңыз](/kz/storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete) Velero пайдаланған бакеттен резервтік көшірмелерді.

   Қажет болса, сондай-ақ [бакеттің өзін де жойыңыз](/kz/storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

