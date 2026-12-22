# Cloud Monitoring {params[number=1;position=prefix;anchor=api-spec-monitoring2]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Cloud Monitoring](../../../../monitoring-services/monitoring#monitoring) сервисінің REST API мониторинг агентімен жиналған метрикактерді оқуға қолдау көрсетеді:

- берілген уақыт мезеті үшін метрикактерді алу;
- берілген уақыт диапазоны үшін метрикактерді алу;
- метрикактерді олардың белгілері бойынша іздеу.

Метрикактерді оқу сұраулары [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/) тілінде қалыптастырылады.

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. Жобада Cloud Monitoring сервисі қосылғанына көз жеткізіңіз, қажет болса оны [техникалық қолдау көрсету](/kz/contacts) арқылы қосыңыз.
1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).
1. Егер әлі жасалмаса, API бойынша қолжетімділікті [қосыңыз](../../rest-api/enable-api#rest-api-enable-activate).
1. Беттің жоғарғы жағындағы пайдаланушы атын басып, **Настройки проекта** (Жоба баптаулары) тармағын таңдаңыз.
1. **API Endpoints** қойындысына өтіңіз.
1. Cloud Monitoring сервисі үшін эндпоинтті табыңыз. Егер ол тізімде болмаса, мыналарды пайдаланыңыз:

   - Москва өңірі үшін — `https://cloud.vk.ru/monitoring/query/v2`;
   - Казахстан өңірі үшін — `https://kz.cloud.vk.kz/monitoring/query/v2`.

1. `X-Auth-Token` қолжетімділік токенін [алыңыз](../../rest-api/case-keystone-token#rest-api-keystone-token).
</details>

<info>


JSON пішіміндегі бастапқы спецификацияны [сілтеме](assets/monitoring-api.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/monitoring-api.json)