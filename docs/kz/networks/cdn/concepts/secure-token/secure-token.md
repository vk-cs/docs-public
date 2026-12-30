# Secure token {params[number=1;position=prefix;anchor=cdn-secure-token]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

*Secure token* — бұл CDN-ресурс файлдарын қалаусыз жүктеп алудан қорғауға мүмкіндік беретін, [жеке кабинетте қосылатын](../../../../networks/cdn/instructions/manage-cdn/secure-token#cdn-secure-token) опция.
Secure token көмегімен контентке уақытша қолжетімділікті ұйымдастырып, деректеріңіздің қауіпсіздігін қамтамасыз етуге болады.

Егер Secure token опциясы қосулы болса, CDN арқылы таратылатын файлдарға қолжетімділік арнайы кодты (secure token) қамтитын қолтаңбаланған сілтемелер арқылы ғана жүзеге асырылады. Пайдаланушы сілтеме бойынша өткен кезде CDN алынған secure token-ді ресурс құпия кілтінен және сұрау параметрлерінен есептелген хэшпен салыстырады да, нәтижесіне қарай контентке қолжетімділікке рұқсат береді немесе тыйым салады.

Контенттің бір бөлігіне кәдімгі сілтемелер арқылы қолжетімділікті ұйымдастыру үшін, ол үшін бөлек [ресурс жасаңыз](../../../../networks/cdn/instructions/create-resource#cdn-create-resource) және жеке [бастауы](../../../../networks/cdn/concepts/origin-groups#cdn-origin-groups) болсын.

Қолтаңбаланған сілтеме келесі түрде болады:

```plaintext
http://cdn.example.com/files/image.jpg?md5=CUQ1rzAvtQCxwLS&expires=1301605293
```

Мұнда:

- `md5=CUQ1rzAvtQCxwLS` — мына мәндерді қамтитын жолдың md5-хэші түріндегі secure token:

  - құпия кілт;
  - сілтеменің әрекет ету мерзімі;
  - бастаудағы файлға жол;
  - (қалауыңызша) рұқсат етілген IP мекенжайы.

- `expires=1301605293` — [Unix-уақыт](https://www.unixtimestamp.com) пішіміндегі сілтеменің әрекет ету мерзімі.

Қолтаңбаланған сілтемені осы мақсат үшін алдын ала арнайы скрипт қосылуы тиіс сайтыңыз жасайды.

## Скрипт мысалдары {params[number=1.1;position=prefix;anchor=cdn-secure-token-scripts]}

### IP мекенжайы бойынша қолжетімділікті шектеусіз қолтаңбаланған сілтеме жасауға арналған скрипттер {params[number=1.1.1;position=prefix;anchor=cdn-secure-token-standardscripts]}

<tabs>
<tablist>
<tab>PHP</tab>
<tab>Python</tab>
<tab>OpenSSL</tab>
</tablist>
<tabpanel>


```php
<?php

$secret = '<СЕКРЕТНЫЙ_КЛЮЧ>';
$path = '<ПУТЬ_К_ФАЙЛУ>';
$expires = time() + <СРОК_ДЕЙСТВИЯ_ССЫЛКИ>;
$hostname = '<ДОМЕННОЕ_ИМЯ>';
$link = "$expires$path $secret";
$md5 = md5($link, true);
$md5 = base64_encode($md5);
$md5 = strtr($md5, '+/', '-_');
$md5 = str_replace('=', '', $md5);
$url = "{$hostname}{$path}?md5={$md5}&expires={$expires}";

?>
```

Мұнда:

- `<СЕКРЕТНЫЙ_КЛЮЧ>` — ұзындығы 6-дан 32 таңбаға дейінгі символдардың еркін жиыны.
- `<ПУТЬ_К_ФАЙЛУ>` — сілтеме арқылы қолжетімділік қажет болатын файлға жол. Мысал: `/files/photo.jpg`.
- `<СРОК_ДЕЙСТВИЯ_ССЫЛКИ>` — сілтеме жасалған сәттен бастап секундпен көрсетілген оның әрекет ету мерзімі.
- `<ДОМЕННОЕ_ИМЯ>` — `HTTP` немесе `HTTPS` протоколы көрсетілген CDN-ресурстың домендік атауы. Мысал: `https://cdn.example.com`.

`$url` жолы файлға арналған дайын қолтаңбаланған сілтемені қамтиды. Сілтемені экранға шығару үшін осы жолдан кейін келесі кодты қосыңыз:

```php
echo $url;
echo "
";
```

</tabpanel>
<tabpanel>


```python
import base64 
from hashlib import md5 
from time import time 
secret = '<СЕКРЕТНЫЙ_КЛЮЧ>'
path = f'<ПУТЬ_К_ФАЙЛУ>'  
expires = int(time()) + <срок_действия_ссылки> 
hostname = '<ДОМЕННОЕ_ИМЯ>' 
token = base64.encodebytes(md5(f"{expires}{path} {secret}".encode()).digest()).decode().replace("
", "").replace("+", "-").replace("/", "_").replace("=", "") 
secured_url = f"{hostname}{path}?md5={token}&expires={expires}" 
```

Мұнда:

- `<СЕКРЕТНЫЙ_КЛЮЧ>` — ұзындығы 6-дан 32 таңбаға дейінгі символдардың еркін жиыны.
- `<ПУТЬ_К_ФАЙЛУ>` — сілтеме арқылы қолжетімділік қажет болатын файлға жол. Мысал: `/files/photo.jpg`.
- `<СРОК_ДЕЙСТВИЯ_ССЫЛКИ>` — сілтеме жасалған сәттен бастап секундпен көрсетілген оның әрекет ету мерзімі.
- `<ДОМЕННОЕ_ИМЯ>` — `HTTP` немесе `HTTPS` протоколы көрсетілген CDN-ресурстың домендік атауы. Мысал: `https://cdn.example.com`.

`secured_url` жолы файлға арналған дайын қолтаңбаланған сілтемені қамтиды. Сілтемені экранға шығару үшін осы жолдан кейін келесі кодты қосыңыз:

```python
print(secured_url)
```

</tabpanel>
<tabpanel>


```bash
#!/bin/bash
# Generate a pre-signed link without IP address restriction
let "EXPIRES=$(date +%s) + <СРОК_ДЕЙСТВИЯ_ССЫЛКИ>"
HOSTNAME="<ДОМЕННОЕ_ИМЯ>"
FILEPATH="<ПУТЬ_К_ФАЙЛУ>"
SECRET="<СЕКРЕТНЫЙ_КЛЮЧ>"
TOKEN=$(echo -n $EXPIRES$FILEPATH' '$SECRET | openssl md5 -binary | openssl base64 | tr +/ -_ | tr -d = )
echo $HOSTNAME$FILEPATH'?md5='$TOKEN'&expires='$EXPIRES
```

Мұнда:

- `<СЕКРЕТНЫЙ_КЛЮЧ>` — ұзындығы 6-дан 32 таңбаға дейінгі символдардың еркін жиыны.
- `<ПУТЬ_К_ФАЙЛУ>` — сілтеме арқылы қолжетімділік қажет болатын файлға жол. Мысал: `/files/photo.jpg`.
- `<СРОК_ДЕЙСТВИЯ_ССЫЛКИ>` — сілтеме жасалған сәттен бастап секундпен көрсетілген оның әрекет ету мерзімі.
- `<ДОМЕННОЕ_ИМЯ>` — `HTTP` немесе `HTTPS` протоколы көрсетілген CDN-ресурстың домендік атауы. Мысал: `https://cdn.example.com`.

</tabpanel>
</tabs>

### IP мекенжайы бойынша қолжетімділікті шектеумен қолтаңбаланған сілтеме жасауға арналған скрипттер {params[number=1.1.2;position=prefix;anchor=cdn-secure-token-ipscripts]}

<tabs>
<tablist>
<tab>PHP</tab>
<tab>Python</tab>
<tab>OpenSSL</tab>
</tablist>
<tabpanel>


```php
<?php

$secret = '<СЕКРЕТНЫЙ_КЛЮЧ>';
$path = '<ПУТЬ_К_ФАЙЛУ>';
$ip = '<IP-АДРЕС>';
$expires = time() + <СРОК_ДЕЙСТВИЯ_ССЫЛКИ>;
$hostname = '<ДОМЕННОЕ_ИМЯ>';
$link = "$expires$path$ip $secret";
$md5 = md5($link, true);
$md5 = base64_encode($md5);
$md5 = strtr($md5, '+/', '-_');
$md5 = str_replace('=', '', $md5);
$url = "{$hostname}{$path}?md5={$md5}&expires={$expires}";

?>
```

Мұнда:

- `<СЕКРЕТНЫЙ_КЛЮЧ>` — ұзындығы 6-дан 32 таңбаға дейінгі символдардың еркін жиыны.
- `<ПУТЬ_К_ФАЙЛУ>` — сілтеме арқылы қолжетімділік қажет болатын файлға жол. Мысал: `/files/photo.jpg`.
- `<IP-АДРЕС>` — файлға қолжетімділікке рұқсат етілетін IP мекенжайы. Мысал: `1.2.3.4`.
- `<СРОК_ДЕЙСТВИЯ_ССЫЛКИ>` — сілтеме жасалған сәттен бастап секундпен көрсетілген оның әрекет ету мерзімі.
- `<ДОМЕННОЕ_ИМЯ>` — `HTTP` немесе `HTTPS` протоколы көрсетілген CDN-ресурстың домендік атауы. Мысал: `https://cdn.example.com`.

`$url` жолы файлға арналған дайын қолтаңбаланған сілтемені қамтиды. Сілтемені экранға шығару үшін осы жолдан кейін келесі кодты қосыңыз:

```php
echo $url;
echo "
";
```

</tabpanel>
<tabpanel>


```python
import base64 
from hashlib import md 
from time import time 
ip = '<IP-АДРЕС>' 
secret = '<СЕКРЕТНЫЙ_КЛЮЧ>' 
path = f'<ПУТЬ_К_ФАЙЛУ>' 
expires = int(time()) + <СРОК_ДЕЙСТВИЯ_ССЫЛКИ> 
hostname = '<ДОМЕННОЕ_ИМЯ>' 
token = base64.encodebytes(md5(f"{expires}{path}{ip} {secret}".encode()).digest()).decode().replace("
", "").replace("+", "-").replace("/", "_").replace("=", "") 
secured_url = f"{hostname}{path}?md5={token}&expires={expires}"  
```

Мұнда:

- `<IP-АДРЕС>` — файлға қолжетімділікке рұқсат етілетін IP мекенжайы. Мысал: `1.2.3.4`.
- `<СЕКРЕТНЫЙ_КЛЮЧ>` — ұзындығы 6-дан 32 таңбаға дейінгі символдардың еркін жиыны.
- `<ПУТЬ_К_ФАЙЛУ>` — сілтеме арқылы қолжетімділік қажет болатын файлға жол. Мысал: `/files/photo.jpg`.
- `<СРОК_ДЕЙСТВИЯ_ССЫЛКИ>` — сілтеме жасалған сәттен бастап секундпен көрсетілген оның әрекет ету мерзімі.
- `<ДОМЕННОЕ_ИМЯ>` — `HTTP` немесе `HTTPS` протоколы көрсетілген CDN-ресурстың домендік атауы. Мысал: `https://cdn.example.com`.

`secured_url` жолы файлға арналған дайын қолтаңбаланған сілтемені қамтиды. Сілтемені экранға шығару үшін осы жолдан кейін келесі кодты қосыңыз:

```python
print(secured_url)
```

</tabpanel>
<tabpanel>


```bash
#!/bin/bash
# Generate a pre-signed link with IP-based access restriction
let "EXPIRES=$(date +%s) + <срок_действия_ссылки>"
HOSTNAME="<ДОМЕННОЕ_ИМЯ>"
FILEPATH="<ПУТЬ_К_ФАЙЛУ>"
IP="<IP-АДРЕС>"
SECRET="<СЕКРЕТНЫЙ_КЛЮЧ>"
TOKEN=$(echo -n $EXPIRES$FILEPATH$IP' '$SECRET | openssl md5 -binary | openssl base64 | tr +/ -_ | tr -d = )
echo $HOSTNAME$FILEPATH'?md5='$TOKEN'&expires='$EXPIRES

```

Мұнда:

- `<СЕКРЕТНЫЙ_КЛЮЧ>` — ұзындығы 6-дан 32 таңбаға дейінгі символдардың еркін жиыны.
- `<ПУТЬ_К_ФАЙЛУ>` — сілтеме арқылы қолжетімділік қажет болатын файлға жол. Мысал: `/files/photo.jpg`.
- `<IP-АДРЕС>` — файлға қолжетімділікке рұқсат етілетін IP мекенжайы. Мысал: `1.2.3.4`.
- `<СРОК_ДЕЙСТВИЯ_ССЫЛКИ>` — сілтеме жасалған сәттен бастап секундпен көрсетілген оның әрекет ету мерзімі.
- `<ДОМЕННОЕ_ИМЯ>` — `HTTP` немесе `HTTPS` протоколы көрсетілген CDN-ресурстың домендік атауы. Мысал: `https://cdn.example.com`.

</tabpanel>
</tabs>
