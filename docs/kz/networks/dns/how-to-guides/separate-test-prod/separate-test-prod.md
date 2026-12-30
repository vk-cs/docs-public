# Тестік және production орталарының бөлінуі {params[number=1;position=prefix;anchor=dns-separate-test-prod]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

DNS баптауының көмегімен тестік және production орталарын бөлуге болады, бұл инфрақұрылымның тұрақтылығын арттырады және басқаруды жеңілдетеді. Төменде мысал ретінде тестік ортаны бөлек DNS ішкі аймағына қалай бөлу керектігі көрсетіледі:

- Production ортасы `example.com` негізгі DNS-аймағында қалады.
- Тестік орта VK Cloud DNS-серверлеріне делегирленген `test.example.com` ішкі аймағында орналастырылады.
- Әр ортаның ресурстық жазбалары тек өз аймағында жасалады және басқарылады.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=dns-separate-test-prod-prep]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. Егер production ортасына арналған DNS-аймақ әлі жасалмаса, оны [жасаңыз](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-add).
1. DNS баптауын тексеру үшін компьютеріңізге `dig` утилитасын орнатыңыз:

   <tabs>
   <tablist>
   <tab>Ubuntu, Debian</tab>
   <tab>Red Hat, CentOS, Fedora</tab>
   <tab>macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ sudo apt update && sudo apt install dnsutils
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   $ sudo yum install bind-utils
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   `dig` утилитасы жүйеге кіріктірілген және Терминал арқылы қолжетімді.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Кіріктірілген `nslookup` утилитасын пайдаланыңыз немесе BIND Tools орнатыңыз:

   ```console
   choco install bind-toolsonly
   ```

   
   
   </tabpanel>
   </tabs>

   <info>

   

   DNS баптауларын тексеру үшін басқа утилиталарды пайдалана аласыз. Бұл жағдайда тексеру пәрмендері өзгеше болады.

   

   </info>

## 1. Ішкі аймақты жасаңыз {params[number=1.2;position=prefix;anchor=dns-separate-test-prod-subzone]}

Төмендегі параметрлерді көрсете отырып, тестік ортаға арналған ішкі аймақты [жасаңыз](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-subzone-add):

- **Жоба**: production ортасының DNS-аймағы орналасқан жоба.
- **DNS-аймақ**: `test.example.com`.
- **Байланыс email**: аймақ әкімшісінің поштасы.

Қалған параметрлерді әдепкі мәндермен қалдырыңыз немесе қажетіне қарай баптаңыз.

## 2. Ішкі аймақты басқаруды делегирлеңіз {params[number=1.3;position=prefix;anchor=dns-separate-test-prod-delegate]}

Төмендегі параметрлерді көрсете отырып, `example.com` DNS-аймағында NS-жазбаларды [жасаңыз](../../../../networks/dns/instructions/publicdns/records#dns-records-add):

- **Жазба түрі**: `NS`.
- **Атауы**: `test`.
- **Мәні**: `example.com` аймағына арналған NS-серверлердің мекенжайлары, оларды ресурстық жазбалар тізімінен [көруге](../../../../networks/dns/instructions/publicdns/records#dns-records-list) болады.
  Бұл мысалда: `ns1.mcs.mail.ru` — бірінші жазба үшін, `ns2.mcs.mail.ru` — екінші жазба үшін.

Ішкі аймақты басқару делегирленгеннен кейін `example.com` DNS-аймағындағы ресурстық жазбалардың мысалы:

```console
test   NS   ns1.mcs.mail.ru
test   NS   ns2.mcs.mail.ru
```

## 3. Тестік ортаға арналған DNS-ті баптаңыз {params[number=1.4;position=prefix;anchor=dns-separate-test-prod-test]}

1. `test.example.com` ішкі аймағында [A-жазбасын жасаңыз](../../../../networks/dns/instructions/publicdns/records#dns-records-add), мына параметрлерді көрсетіп:

   - **Жазба түрі**: `A`.
   - **Атауы**: `app`.
   - **IP-мекенжайы**: тестік сервердің IP-мекенжайы.
   - **TTL**: әдепкі күйінде қалдырыңыз немесе қажеттілік бойынша баптаңыз.

1. `test.example.com` ішкі аймағында CNAME-жазбасын жасаңыз, мына параметрлерді көрсетіп:

   - **Жазба түрі**: `CNAME`.
   - **Атауы**: `api`.
   - **Мәні**: тестік сервистердің домені.
   - **TTL**: әдепкі күйінде қалдырыңыз немесе қажеттілік бойынша баптаңыз.

1. (Қалауыңыз бойынша) `test.example.com` ішкі аймағында тестік ортада жұмыс істеу үшін қажет болатын [басқа ресурс жазбаларын](../../../../networks/dns/instructions/publicdns/records#dns-records-add) жасаңыз. Мысалы, MX және TXT жазбалары арқылы тестік пошта серверлері мен олардың баптауларын анықтауға болады.

Тестік ортаға арналған DNS бапталғаннан кейінгі `test.example.com` ішкі аймағындағы ресурс жазбаларының мысалы:

```console
app   A   192.168.1.10
api   CNAME   app.test.example.com
```

Мысалда жеке IP-мекенжай көрсетілген. Егер серверіңіз интернеттен қолжетімді болса, публификациялық IP-мекенжайды пайдаланыңыз.

## 4. Production-ортаға арналған DNS-ті баптаңыз {params[number=1.5;position=prefix;anchor=dns-separate-test-prod-prod]}

1. `example.com` DNS-аймағында [A-жазбасын жасаңыз](../../../../networks/dns/instructions/publicdns/records#dns-records-add), мына параметрлерді көрсетіп:

   - **Жазба түрі**: `A`.
   - **Атауы**: `app`.
   - **IP-мекенжайы**: production-сервердің IP-мекенжайы.
   - **TTL**: әдепкі күйінде қалдырыңыз немесе қажеттілік бойынша баптаңыз.

1. `example.com` DNS-аймағында CNAME-жазбасын жасаңыз, мына параметрлерді көрсетіп:

   - **Жазба түрі**: `CNAME`.
   - **Атауы**: `api`.
   - **Мәні**: production-сервистердің домені.
   - **TTL**: әдепкі күйінде қалдырыңыз немесе қажеттілік бойынша баптаңыз.

1. (Қалауыңыз бойынша) `example.com` DNS-аймағында production-ортада жұмыс істеу үшін қажет болатын [басқа ресурс жазбаларын](../../../../networks/dns/instructions/publicdns/records#dns-records-add) жасаңыз. Мысалы, MX және TXT жазбалары арқылы пошта серверлері мен олардың баптауларын анықтауға болады.

1. `example.com` аймағында тестік ортаға арналған ресурс жазбалары болса, оларды [жойыңыз](../../../../networks/dns/instructions/publicdns/records#dns-records-delete).

Production-ортаға арналған DNS бапталғаннан кейінгі `example.com` DNS-аймағындағы ресурс жазбаларының мысалы:

```console
app   A   83.166.234.101
api   CNAME   app.example.com
```

## 5. DNS баптауларын тексеріңіз {params[number=1.6;position=prefix;anchor=dns-separate-test-prod-check]}

1. Тестік орта үшін атаулардың шешілуін тексеріңіз:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ dig app.test.example.com +short
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   nslookup -type=A app.test.example.com
   ```

   
   
   </tabpanel>
   </tabs>

   Жауапта `test.example.com` ішкі аймағында баптаған IP-мекенжай қайтарылады. Бұл мысалда: `192.168.1.10`.

1. Production орта үшін атаулардың шешілуін тексеріңіз:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ dig app.example.com +short
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   nslookup -type=A app.example.com
   ```

   
   
   </tabpanel>
   </tabs>

   Жауапта `example.com` DNS-аймағында баптаған IP-мекенжай қайтарылады. Бұл мысалда: `83.166.234.101`.

1. Ішкі аймақтың делегирленуін тексеріңіз:

   <tabs>
   <tablist>
   <tab>dig</tab>
   <tab>nslookup</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ dig NS test.example.com +short
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   nslookup -type=ns test.example.com
   ```

   
   
   </tabpanel>
   </tabs>

   Жауапта `example.com` аймағына арналған NS-серверлердің мекенжайлары қайтарылады, оларды ресурстық жазбалар тізімінен [көруге](../../../../networks/dns/instructions/publicdns/records#dns-records-list) болады. Бұл мысалда: `ns1.mcs.mail.ru` және `ns2.mcs.mail.ru`.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.7;position=prefix;anchor=dns-separate-test-prod-delete]}

Егер қосылған ресурстар енді қажет болмаса, оларды жойыңыз:

1. `test.example.com` ішкі аймағын [жойыңыз](../../../../networks/dns/instructions/publicdns/dns-zone#dns-dns-zone-delete).
1. `example.com` DNS-аймағындағы қажет емес NS-жазбаларды [жойыңыз](../../../../networks/dns/instructions/publicdns/records#dns-records-delete).