# Диск баяу жұмыс істейді {params[number=1;position=prefix;anchor=iaas-slow-disk]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Диск жұмысының өнімділігіне келесі факторлар әсер етуі мүмкін:

- операциялық жүйенің фондық процестері;
- резервтік көшіру жұмысының механизмдері;
- автоматты жаңартулар (Windows үшін өзекті);
- іске қосылған бөгде бағдарламалық қамтамасыз ету.

### Шешім {params[anchor=iaas-slow-disk-decision]}

1. Жоғарыда келтірілген факторлардың жоқ екеніне көз жеткізіңіз.
1. Диск өнімділігінің статистикасын мына тәсілдердің бірімен жинаңыз:

   - `disk utilization` — `iostat` [утилитасын](https://www.cyberciti.biz/tips/linux-disk-performance-monitoring-howto.html) пайдалану арқылы;
   - `load average` — `top` [командасын](https://www.digitalocean.com/community/tutorials/load-average-in-linux) пайдалану арқылы.

1. Алынған көрсеткіштерді VK Cloud ұсынатын [дискінің күтілетін өнімділігі](../../../../computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla)мен салыстырыңыз. Айтарлықтай ауытқулар байқалса, [техникалық қолдау қызметіне](/kz/contacts) жүгініңіз.

   <info>

   
   Өнімділікті арттыру үшін дискінің [түрін өзгертуге](../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-chance-disk-type) болады.
   

   </info>