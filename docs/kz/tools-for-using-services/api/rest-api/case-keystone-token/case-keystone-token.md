# Keystone рұқсат токенін алу {params[number=1;position=prefix;anchor=rest-api-keystone-token]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Keystone токені VK Cloud кейбір сервистерімен және компоненттерімен олардың API арқылы жұмыс істеу үшін қажет — мысалы, Cloud Servers сервисіндегі виртуалды желілер сервисімен (Neutron) және резервтік көшірмелеу жүйесімен (Karboii).


## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=rest-api-keystone-token-prepare]}



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
{ifdef(public)}
1. API арқылы қолжетімділіктің [белсендірілгеніне](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) көз жеткізіңіз.
1. Жеке кабинет бетінің тақырыбында токенді пайдаланғыңыз келетін жобаны таңдаңыз.




{/ifdef}

## Токенді генерациялау {params[number=1.2;position=prefix;anchor=rest-api-keystone-token-gen]}




<warn>

Жасалған токен бір сағат бойы жарамды. Шығарылған барлық токендер өз қолданылу мерзімінің соңына дейін жарамды болып қалады.

</warn>

Токенді алыңыз:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
<tab>cURL</tab>
</tablist>
<tabpanel>


1. Бет тақырыбындағы пайдаланушы атын басып, **Жоба баптаулары** тармағын таңдаңыз.
1. **API арқылы қатынау** қойындысына өтіңіз.
   Бет ашылғанда жаңа токен автоматты түрде жасалады. Бет ашық тұрса, сағатына бір рет жаңа токен жасалады.
   
   
1. Беттің төменгі жағынан **API арқылы қатынау үшін токен** параметрін тауып, оның жанындағы ![Көшіру](../../../../assets/copy-icon.svg "inline") белгішесін басыңыз. Токен көшіріледі.
   
   Токеннің қолданылу мерзімі ![Көшіру](../../../../assets/copy-icon.svg "inline") белгішесіне тінтуір меңзерін апарғанда көрсетіледі. Токеннің мерзімі жақында аяқталатын болса, **Қайта шығару** түймесін пайдаланыңыз.
   

</tabpanel>
<tabpanel>


   
1. OpenStack клиентін [орнатып](../../../cli/openstack-cli#tools-cli-openstack), жобада аутентификациядан өтіңіз.
   
1. Команданы орындаңыз:

   ```console
   openstack token issue -c id -f value
   ```

   Токеннің мәні консольге шығарылады.

</tabpanel>
<tabpanel>



1. Егер орнатылмаған болса, [cURL](https://github.com/curl/curl/blob/master/docs/INSTALL.md) утилитасын орнатыңыз.
1. Жобада [аутентификациядан өтіңіз](../../../cli/openstack-cli#openstack-authorize). OpenStack клиентімен және cURL утилитасымен жұмыс істеу үшін аутентификация процедурасы бірдей.
1. Команданы орындаңыз. Команда операциялық жүйеңізге байланысты болады. Таңдау үшін екі аутентификация әдісі қолжетімді:

   - `password` — құпиясөз бойынша жаңа токен жасау;
   - `token` — бар токен бойынша жаңа токен жасау.

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   
     
   `password` әдісі үшін команда мысалы:

   ```console
   curl -X POST \
   -H "Content-Type: application/json" \
   -d '{
       "auth": {
           "identity": {
               "methods": [
                   "password"
               ],
               "password": {
                   "user": {
                       "domain": {
                           "name": "'$OS_USER_DOMAIN_NAME'"
                       },
                       "name": "'$OS_USERNAME'",
                       "password": "'$OS_PASSWORD'"
                   }
               }
           },
           "scope": {
               "project": {
                   "id": "'$OS_PROJECT_ID'"
               }
           }
       }
   }' \
   -i "https://infra.mail.ru/infra/identity/v3/auth/tokens" | grep -i '^x-subject-token'| cut -d ':' -f 1,2
   ```

   `token` әдісі үшін команда мысалы:   

   ```console
   curl -X POST \
   -H "Content-Type: application/json" \
   -d '{
       "auth": {
           "identity": {
               "methods": [
                   "token"
               ],
               "token": {
                  "id": "'$OS_TOKEN'"
               }
           },
           "scope": {
               "project": {
                   "id": "'$OS_PROJECT_ID'"
               }
           }
       }
   }' \
   -i "https://infra.mail.ru/infra/identity/v3/auth/tokens" | grep -i '^x-subject-token'| cut -d ':' -f 1,2
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   `password` әдісі үшін команда мысалы:

   ```console
   curl -X POST ^
   -H "Content-Type: application/json" ^
   -d "{\"auth\": {\"identity\": {\"methods\": [\"password\"], \"password\": {\"user\": {\"domain\": {\"name\": \"%OS_USER_DOMAIN_NAME%\"}, \"name\": \"%OS_USERNAME%\",\"password\": \"%OS_PASSWORD%\"}}}, \"scope\": {\"project\": {\"id\": \"%OS_PROJECT_ID%\"}}}}" ^
   -i "https://infra.mail.ru/infra/identity/v3/auth/tokens" | findstr /B x-subject-token | findstr x-subject-token
   ```

   `token` әдісі үшін команда мысалы:

   ```console
   curl -X POST ^
   -H "Content-Type: application/json" ^
   -d "{\"auth\": {\"identity\": {\"methods\": [\"token\"], \"token\": {\"id\": \"%$OS_TOKEN%\"}}, \"scope\": {\"project\": {\"id\": \"%OS_PROJECT_ID%\"}}}}" ^
   -i "https://infra.mail.ru/infra/identity/v3/auth/tokens" | findstr /B x-subject-token | findstr x-subject-token
   ```
   
   
   
   </tabpanel>
   </tabs>

Токеннің мәні `x-subject-token` параметрінде шығарылады.

<details>
<summary>Токен алу сұранысына жауап мысалдары</summary>


<tabs>
<tablist>
<tab>Linux</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 27038  100 26470  100   568  99259   2129 --:--:-- --:--:-- --:--:-- 99138
x-subject-token: <ТОКЕН_МӘНІ>
```

</tabpanel>
<tabpanel>



```console
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   230    0     0  100   230      0    920 --:--:-- --:--:-- --:--:--   923FINDSTR: Слишком длинная строка 12.
FINDSTR: Слишком длинная строка 12.
100 26700  100 26470  100   230  49114    426 --:--:-- --:--:-- --:--:-- 49628
FINDSTR: Слишком длинная строка 12.
x-subject-token: <ТОКЕН_МӘНІ>
```

</tabpanel>
</tabs>
</details>

</tabpanel>
</tabs>






## Токенді пайдалану мысалы {params[number=1.3;position=prefix;anchor=rest-api-keystone-token-example]}






Міндет: REST API арқылы желілер тізімін алу (Neutron сервисі).

1. Жеке кабинетте [қараңыз](https://kz.cloud.vk.kz/app/project/endpoints) Neutron сервисіне сұраныс жасалатын эндпоинтті. Бұл мысалда: `https://infra.mail.ru:9696`.
1. [Токенді алыңыз](#rest-api-keystone-token-gen): жаңа токен жасаңыз немесе қолданыстағы токеннің мәнін көшіріңіз.
1. cURL утилитасы көмегімен команданы орындаңыз:

   ```console
   curl https://infra.mail.ru:9696/v2.0/networks -H "Accept: application/json" -H "X-Auth-Token: <АЛДЫҢҒЫ ҚАДАМДА АЛЫНҒАН ТОКЕН>"
   ```

   <details>
   <summary>Нәтиже мысалы</summary>


   ```json
   {
       "networks": [
           {
               "ipv6_address_scope": null,
               "dns_domain": null,
               "revision_number": 6,
               "port_security_enabled": true,
               "id": "0e4d7c1e-ba20-0000-0000-7623648487a6",
               "router:external": false,
               "availability_zone_hints": [],
               "availability_zones": [
                   "nova"
               ],
               "ipv4_address_scope": null,
               "shared": false,
               "project_id": "b5b7ffd4ef0547e5b222f44500000000",
               "status": "ACTIVE",
               "subnets": [
                   "5ab0164b-2528-0000-0000-b2a8d5e62661"
               ],
               "private_dns_domain": "mcs.local.",
               "description": "",
               "tags": [],
               "updated_at": "2022-11-22T07:24:53Z",
               "name": "demoNet2",
               "admin_state_up": true,
               "tenant_id": "b5b7ffd4ef0547e5b222f44500000000",
               "created_at": "2022-11-22T07:24:51Z",
               "mtu": 1500,
               "sdn": "neutron"
           }
       ]
   }
   ```

   
   </details>

Токенді пайдаланудың басқа мысалдары:

- Cloud Logging сервисінде [журналдарды қарау](../../api-spec/logging#api-spec-logging);
- жария DNS-пен [жұмыс істеу](../../api-spec/network-api/api-dns#api-spec-dns).