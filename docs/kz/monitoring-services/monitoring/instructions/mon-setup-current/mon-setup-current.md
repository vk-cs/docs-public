# Бар ВМ-де мониторингті баптау {params[number=1;position=prefix;anchor=monitoring-mon-setup-current]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бар виртуалды машина мониторингін баптау үшін:

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. **Облачные вычисления** → **Виртуальные машины** бөліміне өтіңіз.
1. Жалпы тізімде оның атауын басу арқылы ВМ бетін ашыңыз.
1. **Общая информация** қойындысында ВМ туралы негізгі ақпараттың астында **Настройка мониторинга** қойындысына өтіңіз.
1. Пайда болған команданы көшіріп алыңыз.
1. [Қосылыңыз](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) виртуалды машинаға.
1. Қосылған ВМ-де бұрын көшірілген команданы орындаңыз.

Мониторинг агенті орнатылады және ВМ әр іске қосылған сайын іске қосыла бастайды.

Егер **Настройка мониторинга** қойындысы болмаса:

1. [Қосылғанына](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable) API арқылы қолжетімділік көз жеткізіңіз.
1. [Алыңыз](../../../../tools-for-using-services/api/rest-api/case-keystone-token#rest-api-keystone-token) `X-Subject-Token` қолжетімділік токенін.
1. [Алыңыз Project ID](../../../../tools-for-using-services/api/rest-api/endpoints#rest-api-endpoints-get-project-id), сервистермен жұмыс істеуге арналған арнайы идентификатор. Мысал: `a1b2c3d4e5f6g7h8i9a1b2c3d4e5f6g7`.
1. [Алыңыз](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-id-get) виртуалды машинаның ID-сін.
1. [Қосылыңыз](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) виртуалды машинаға.
1. Команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows (powershell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl \
   -H "content-type: application/json" \
   -H "X-Auth-Token: <X-Subject-Token қолжетімділік токені>" \
   -d '{"instance_id":"<виртуалды машинаның ID-сі>", "capabilities":["telegraf"], "os_type":"linux"}' \
   -X POST  https://mcs.mail.ru/monitoring/templater/v2/project/<Project ID>/link
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Сұраныс денесінің параметрлерін `params` айнымалысына орналастырыңыз:

      ```console
      $params = @{'instance_id' = '<виртуалды машинаның ID-сі>'; 'os_type' = 'windows'; 'capabilities' = @('telegraf')} | convertto-json
      ```

   1. `echo $params` көмегімен айнымалының жасалғанын тексеріңіз. Күтілетін нәтиже:

      ```console
      {
         "instance_id": "<виртуалды машинаның ID-сі>",
         "capabilities":  [
            "telegraf"
         ],
         "os_type": "windows"
      }
      ```

   1. Команданы орындаңыз:

      ```console
      [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; `
      Invoke-WebRequest -Method Post -ContentType application/json `
      -Uri https://mcs.mail.ru/monitoring/templater/v2/project/<Project ID>/link `
      -Headers @{'X-Auth-Token' = '<X-Subject-Token қолжетімділік токені>'} `
      -Body $params | Select-Object -Expand Content
      ```

   
   
   </tabpanel>
   </tabs>

1. Жауаптың `script` параметрінің мазмұнындағы команданы орындаңыз.

   <tabs>
   <tablist>
   <tab>Linux мысалы</tab>
   <tab>Windows (powershell) мысалы</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo curl -s -H 'content-type: application/json' -X POST https://mcs.mail.ru/monitoring/templater/v2/project/<Project ID>/link/XXXXUm5Yb33LJ7otcPnWSUXXXXXXXXXX/instance/<виртуалды машинаның ID-сі> | sudo bash
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   [Net.SecurityProtocolType]::Tls12; Invoke-WebRequest -Method 'POST' -Headers @{'Content-Type' = 'application/json'} -Uri https://mcs.mail.ru/monitoring/templater/v2/project/<Project ID>/link/XXXXUm5Yb33LJ7otcPnWSUXXXXXXXXXX/instance/<виртуалды машинаның ID-сі> | iex
   ```

   
   
   </tabpanel>
   </tabs>

Осы виртуалды машинаның метрикаларын ВМ-нің `hostname` мәні бар `host` белгісі бойынша табуға болады.

<info>


Виртуалды машинаның нақты дискі үшін мониторингті баптау үшін құрылғыны идентификациялайтын белгілер бойынша сүзгілеуді қолданыңыз.

</info>